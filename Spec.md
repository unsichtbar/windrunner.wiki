# windrunner specification

This page specifies what windrunner is and does, at `0.1.0-SNAPSHOT` (`main` at commit `7450d97`, 22 October 2026). It states each behaviour as a numbered rule, so an issue, a review or an ADR can cite one, such as "J7". [The appendix](Specification-appendix) gives the names and shapes to match: every public signature, the tables, the refusal messages and the jobs UI's contract. [The guide](https://forgejo.ultima.sh/Ultima/windrunner/src/branch/main/docs/guide/README.md) explains the rules with samples, [the ADRs](https://forgejo.ultima.sh/Ultima/windrunner/src/branch/main/docs/adr) give the reasons, and [the glossary](https://forgejo.ultima.sh/Ultima/windrunner/src/branch/main/GLOSSARY.md) defines the words.

*Must* means the build, the app's startup or a test fails, or windrunner refuses at runtime, when the rule is broken. *Should* is a convention that nothing checks. [Open questions](#open-questions) lists what is not decided yet.

## 1. Scope

windrunner is a framework on Spring Boot 4, Java 25 and Maven, for one business app built from many features. It gives the app:

- pairs, and build rules that keep them apart;
- one web API per app, with an exact OpenAPI contract and RFC 9457 errors;
- events between pairs, kept in the database until delivered;
- integrations with external systems, and a log of every exchange;
- jobs and workflows for a business date, on Spring Batch, shared by every instance;
- workloads, fanned out in-process or in AWS Lambda;
- feature tests of one pair, and HTTP clients for any `-api`;
- a UI architecture for React, its lint rule, and a jobs UI.

It does not provide, and is not meant for:

- **Microservices.** A pair always runs in-process, in the one app that assembles it ([ADR 0014](https://forgejo.ultima.sh/Ultima/windrunner/src/branch/main/docs/adr/0014-pairs-always-run-in-process.md), [0015](https://forgejo.ultima.sh/Ultima/windrunner/src/branch/main/docs/adr/0015-a-pair-belongs-to-one-app.md)).
- **Builds other than Maven, or apps not on Spring Boot.**
- **A message broker.** Events stay in the process.
- **A scheduler.** Nothing starts a job or a workflow on its own.
- **Fan-out anywhere but in-process or Lambda,** or in more than one round.
- **A stable API.** windrunner is before 1.0, and its API changes as the examples find what they need.

## 2. Modules

Every windrunner module is in the group `sh.ultima.windrunner`, at the version in `windrunner.version`.

| Module | What it is |
|---|---|
| `windrunner` | The root pom, which every app inherits: Spring Boot's parent, versions, the test setup, and the pair rules on every module |
| `architecture-enforcer` | The Maven Enforcer rules `pairRules` and `windrunnerStandsAlone` |
| `test-support` | `@FeatureTest`, `StandInJob`, `ApiClients` |
| `workloads` | `Workload`, `Fanout`, `InProcessFanout`, `WorkloadHandler` |
| `lambda-fanout` | `WorkloadsConfiguration`: a `Fanout` that invokes Lambda |
| `jobs` | `Job`, `SimpleJob`, `FanoutJob`, `Workflow`, `Jobs`, `RunPolicies`, `JobsApi`, `InlineJobs` |
| `batch-jobs` | `BatchJobsConfiguration`: `Jobs` on Spring Batch |
| `integration-api`, `integration-impl` | `Integration`, `ExchangeLog`, `IntegrationsApi`; `IntegrationCore` |
| `events` | `EventsConfiguration`, `EventDelivery` |
| `security` | `SecurityConfiguration`, `SystemCaller` |
| `web` | `WebConfiguration`: the exact contract, and serving the UIs |
| `jobs-web` | `JobsApiConfiguration`: the jobs web API and the jobs UI |
| `jobs-ui` | The jobs UI |
| `ui-lint` | The boundaries rule for UIs |

`architecture-enforcer-test` and `examples/sample-app` are windrunner's own tests, and are not published.

- **M1.** An app gets a capability by importing its configuration class, beside its own pairs' configuration classes. Nothing is on until the app imports it.
- **M2.** An app that does not use a capability must not need its dependencies on the classpath. An app without jobs has neither `jobs` nor `jobs-ui`. An app whose workloads all run in-process needs no AWS region or credentials.
- **M3.** windrunner keeps its HTTP paths for UIs under `/windrunner/`. Every other path is the app's, apart from the endpoints in [§13](#13-endpoints).

## 3. The pair rules

A module's kind is the suffix of its artifactId. `<app>` is the module's groupId.

| Kind | Suffix | May depend on, of the app and of windrunner |
|---|---|---|
| api | `-api` | other `-api` modules. Never Spring Boot. |
| impl | `-impl` | anything but an `-impl`, or a module that brings one |
| workload | `-workload` | windrunner's `workloads` only, and no Spring. Anything in test scope. |
| not a pair module | anything else | anything |

- **P1.** The root pom must run `pairRules` on every module of windrunner and of every app that inherits it, in `validate`, before anything compiles.
- **P2.** The rules must check transitive dependencies, through Enforcer's `bannedDependencies`.
- **P3.** The api and workload rules are allow-lists: they ban everything of `<app>` and of windrunner, then let the listed patterns back in. The impl rule bans only `<app>:*-impl` and `sh.ultima.windrunner:*-impl` ([ADR 0019](https://forgejo.ultima.sh/Ultima/windrunner/src/branch/main/docs/adr/0019-an-impl-may-depend-on-anything-but-another-impl.md)).
- **P4.** Libraries from outside the app and windrunner are not limited, except Spring Boot in an `-api` and Spring in a workload.
- **P5.** `-Denforcer.skip=true` and `-Denforcer.fail=false` must not turn the rules off. Only overriding the `pair-rules` execution in a module's own pom does, and no module should.
- **P6.** A broken rule must fail with a message that names the kind of rule, the module and the dependency that broke it.
- **P7.** `windrunnerStandsAlone`: a module of windrunner's group must not depend on a module of another group that builds in the same build. The root pom names no app.
- **P8.** `architecture-enforcer-test` must build one small project per rule, each inheriting the real root pom, and check that it passes or fails with the expected message. There are fourteen today.

The rules check modules, not the code in them. A module whose name has no pair suffix, such as `catalog-core`, is not checked at all, so pair modules should always carry their suffix.

## 4. Pairs

A feature, or an integration, is a pair: an `-api`, the contract, and an `-impl`, which fulfils it.

### The -api

- **A1.** An `-api` holds records, exceptions, constants, exactly one `@HttpExchange` interface, and any in-process interfaces the pair offers other pairs. It should hold no logic.
- **A2.** The `@HttpExchange` interface is the pair's web API. The `-impl`'s controller implements it, other pairs inject it and call it in-process, and tests build HTTP clients from it ([ADR 0001](https://forgejo.ultima.sh/Ultima/windrunner/src/branch/main/docs/adr/0001-one-interface-for-in-process-and-http-callers.md)).
- **A3.** An in-process interface is a plain Java interface with no web annotations. It is never a route and never in the contract. Its name has no `Api` suffix, and a bean of its own implements it, not the controller ([ADR 0016](https://forgejo.ultima.sh/Ultima/windrunner/src/branch/main/docs/adr/0016-a-pair-can-offer-in-process-interfaces.md)).
- **A4.** Requests and answers are records. Bean Validation on a request record applies where the interface says `@Valid`.
- **A5.** A record component that can be null must be marked JSpecify `@Nullable`. Every other component is never null.
- **A6.** An exception a caller may see is in the `-api`, and extends `ErrorResponseException`, so the server answers with a problem detail and a client gets the same status. The interface method's Javadoc should say which statuses it answers with.
- **A7.** The names of the jobs a pair offers are constants in the `-api`, in a class named for the pair, such as `PostingsJobs` ([ADR 0022](https://forgejo.ultima.sh/Ultima/windrunner/src/branch/main/docs/adr/0022-feature-tests-stand-in-for-other-pairs-jobs.md)).
- **A8.** An event the pair publishes is a record in its `-api`.

### The -impl

- **I1.** An `-impl` has one public class, its configuration class, named `<Name>Feature` or `<Name>Integration`, which scans its own package. Everything else is package-private.
- **I2.** The configuration class's Javadoc should name the other pairs' `-api` beans it needs.
- **I3.** A pair owns its tables. No pair reads or writes another pair's tables; it asks that pair's `-api`.
- **I4.** An `-impl` carries its own Flyway migrations in `src/main/resources/db/migration`, versioned by timestamp (`V2026_10_17_1000__…`), so pairs never clash. Table names should start with the pair's name.
- **I5.** An app adds a pair by depending on its `-impl` and importing its configuration class.

### Calls and transactions

- **C1.** A pair reaches another only through its `-api`: an injected interface for an answer now, an event for a reaction later, `requires` for another pair's job, or a workflow for an order of jobs.
- **C2.** A pair belongs to one app. Another app reaches it through an integration, never through its `-api` ([ADR 0015](https://forgejo.ultima.sh/Ultima/windrunner/src/branch/main/docs/adr/0015-a-pair-belongs-to-one-app.md)).
- **C3.** A transaction covers one pair's tables, and nothing else. `@Transactional` goes on the `-impl` method that makes one operation's changes. It does not go on the `-api`, on a controller that only delegates, or around calls to other pairs or external systems.
- **C4.** A method that coordinates several pairs has no transaction. Each call commits on its own, and the coordinator undoes earlier calls itself when a later one fails.
- **C5.** Code several `-impl` modules share, which no pair owns, goes in a module of the app with no pair suffix. It has no routes and no tables, and must not bring an `-impl`.

## 5. The web contract

- **W1.** `WebConfiguration` registers `WebApiContract` and `UiRoutes`, and nothing else. The `web` module brings springdoc.
- **W2.** In every contract the app publishes, every component of an `-api` record must be required. A `@Nullable` component is still required, and its type also allows `null`, as OpenAPI 3.1 writes it: `"null"` among its types, `anyOf` with `null` for a reference, or `null` among an enum's values.
- **W3.** Every operation must have a `default` response of `application/problem+json`, with a `ProblemDetail` schema of `type`, `title`, `status`, `detail` and `instance`.
- **W4.** An `-api` record is a record whose class name contains `.api.`, in `sh.ultima.windrunner` or in a package named by `windrunner.web.api-packages`. Records outside those packages are left as springdoc writes them.
- **W5.** Two `-api` records with the same simple name must stop the app from starting, since their schemas would clash.
- **W6.** The app publishes one springdoc group per UI, so each UI sees only its own operations. The jobs UI's group, `jobs-ui`, matches `/api/jobs/**`, `/api/job-runs/**`, `/api/workflows/**` and `/api/workflow-runs/**`. A group must not have the name of another bean, such as `jobs`.
- **W7.** The app sets `spring.mvc.problemdetails.enabled: true`.

### Serving UIs

- **W8.** `UiRoutes` serves the app's UI from `classpath:/static/` at `/`, and each `Ui` bean's UI at its path. A `Ui` bean's UI always routes in the browser. The app's UI does only if `windrunner.web.spa` is true; it is false by default, for an app with no UI or one whose pages are files or controllers.
- **W9.** It resolves a path in this order:
  1. A path under `windrunner/` that no `Ui` bean declares is a 404.
  2. A readable file is served.
  3. A path in no `Ui` bean's UI is a 404, unless `windrunner.web.spa` is true.
  4. A path that starts with `api/`, `actuator/` or `v3/`, or whose last segment has a dot, is a 404 if no file matched.
  5. Any other path gets the `index.html` of the UI it is in, or the app's. A UI with no `index.html` is a 404.

## 6. Callers and security

- **S1.** windrunner has no caller type of its own. Spring Security says who is calling, over HTTP and in-process alike, and a pair checks its caller with `@PreAuthorize` ([ADR 0020](https://forgejo.ultima.sh/Ultima/windrunner/src/branch/main/docs/adr/0020-callers-are-spring-securitys-and-the-system-is-one.md)).
- **S2.** A pair that calls another in-process carries its caller with it.
- **S3.** With `SecurityConfiguration`, every `SecurityFilterChain` of the app answers a missing caller with 401 and a refused one with 403, as problem details. A failed HTTP basic sign-in keeps Spring Security's own 401, with no body.
- **S4.** The system is a caller with the role `SYSTEM`. `SystemCaller.call(...)` runs code as the system, and `SystemCaller.isCurrent()` says whether it is.
- **S5.** With `SecurityConfiguration`, event listeners, `@Async` methods and jobs run as the system, even when a person's request started them.
- **S6.** In an app with Spring Security, the jobs web API and the jobs UI need the role `windrunner.jobs-web.role` (`JOBS_ADMIN`), checked after the app's own chain. Without Spring Security they are open to anyone who can reach the app.

## 7. Events

- **E1.** A pair publishes an event with `ApplicationEventPublisher`, inside the transaction that made it true. The event is stored with the change, and delivered only if the change commits.
- **E2.** With `EventsConfiguration`, the app keeps every event in `event_publication`, one row per listener, until that listener has handled it.
- **E3.** A listener is an `@ApplicationModuleListener` in the listening pair's `-impl`. It runs after the publisher's commit, on a thread of its own, in a transaction of its own.
- **E4.** Delivery is at least once, late, concurrent and in no fixed order. Listeners must be idempotent, and should check the current state before acting.
- **E5.** When the app starts, it delivers again every publication still incomplete: a listener that failed, or one that never ran. Nothing retries a failed listener while the app runs.
- **E6.** `EventsConfiguration` defaults `spring.modulith.events.jdbc.schema-initialization.enabled` and `spring.modulith.events.republish-outstanding-events-on-restart` to `true`. The app's own settings win.
- **E7.** `EventDelivery.outstanding()` counts incomplete publications, and `awaitDelivered(timeout)` waits until there are none, or throws saying how many are left.
- **E8.** Completed publications are kept. Nothing reads or deletes them.

## 8. Integrations

- **N1.** An integration is a pair that connects the app to one external system. It is `INBOUND` if the system calls the app, `OUTBOUND` if the app calls the system.
- **N2.** Each integration pair registers one `Integration` bean: a stable id, a name, the external system, a direction, a description, and settings for an operator, never secrets. Two integrations with one id must stop the app.
- **N3.** An outbound integration's port is an in-process interface in its `-api`. An inbound integration's web API is its `-api`'s `@HttpExchange` interface. The external system's words stay in the integration's `-impl`.
- **N4.** `ExchangeLog.record(id, outcome, summary)` records one exchange, in a transaction of its own (`REQUIRES_NEW`), so it survives the caller's rollback. A summary over 500 characters is cut.
- **N5.** `ExchangeLog.track(id, summary, exchange)` records `SUCCEEDED` if the exchange returns, and `FAILED` with the exception's message if it throws, then returns or rethrows what the exchange did.
- **N6.** An integration's `-impl` depends on `integration-api`. The app imports `IntegrationCore` from `integration-impl`, which stores exchanges in `integration_exchange`.
- **N7.** `IntegrationsApi` reports each integration with its counts of succeeded and failed exchanges, and the time and outcome of its last one, null before the first. `listExchanges` returns at most 200, newest first.
- **N8.** Bursts of inbound requests should go through a queue the server drains ([ADR 0004](https://forgejo.ultima.sh/Ultima/windrunner/src/branch/main/docs/adr/0004-inbound-bursts-go-through-a-queue.md)).

## 9. Jobs

### What a job is

- **J1.** A job has a name, the names of the jobs it requires, the dates of those it requires (`requiredDates`, the job's own date unless it says otherwise), and the dates it applies to (`appliesOn`, every date unless it says otherwise).
- **J2.** A job is a `SimpleJob`, with `run(BusinessDate)`, or a `FanoutJob<I, O>`, with `split(Run)`, `workload()` and `merge(Run, outputs)`. A `Run` carries the run's id and its business date, null for a run submitted to run once ([ADR 0021](https://forgejo.ultima.sh/Ultima/windrunner/src/branch/main/docs/adr/0021-a-job-gets-its-run-and-may-require-other-dates.md)).
- **J3.** A pair registers its jobs as beans, package-private in its `-impl`. Jobs refer to each other by name, not by class.
- **J4.** A job fails by throwing. The run's `failure` is a note from fencing or recovery if there is one, else the first chunk that failed, else the first line of the exception.

### Runs

- **J5.** A job and a business date are one run. Running the job again for that date resumes the run if it failed. It is refused if the run succeeded or did not apply. The run's id stays the same when it is resumed.
- **J6.** A job runs alone for a date only when every job it requires is done for each required date: succeeded or not applicable. Otherwise `Jobs` refuses with `RequirementsNotMetException`, naming the missing dates.
- **J7.** On a date the job does not apply to, it does not run, and its run is recorded as `NOT_APPLICABLE`. It counts as done for jobs that require it, and its own requirements are not checked. `appliesOn` is asked when a run starts, not when a failed run resumes ([ADR 0017](https://forgejo.ultima.sh/Ultima/windrunner/src/branch/main/docs/adr/0017-a-job-says-which-dates-it-applies-to.md)).
- **J8.** windrunner has no calendar. A job's `appliesOn` and `requiredDates` use the app's.
- **J9.** At most one run of a name goes on at a time, across every instance. A second is refused with `JobAlreadyRunningException`, naming the run and the instance.
- **J10.** `Jobs.submit(fanoutJob)` runs a fan-out job once, now, with no business date. Each submit is a new run. Only a registered fan-out job bean may be submitted; anything else is an `IllegalArgumentException`.
- **J11.** Every `Jobs` call answers at once. The run goes on in the background, except on `InlineJobs` (T5).
- **J12.** `RunStatus` gives a run's state (`QUEUED`, `RUNNING`, `SUCCEEDED`, `FAILED`, `NOT_APPLICABLE`), its chunks done and in total, where it runs, when it was submitted and finished, its failure, the instance running it, and its business date.
- **J13.** `BatchJobs` and `InlineJobs` must apply the same rules, from one class, `RunPolicies`, and throw the same exceptions: `NoSuchJobException`, `RequirementsNotMetException`, `JobAlreadyRunningException`, `RunRefusedException`, `RunNotFoundException`.

### On Spring Batch

- **J14.** With `BatchJobsConfiguration`, every `Job` and `Workflow` bean is a Spring Batch job of the same name, in the app's database. The business date is its one identifying parameter, `business.date`. A submitted run gets a parameter of its own instead.
- **J15.** A simple job is one step. A fan-out job is three: *split* stores every chunk's input in `jobs_chunk`, *fan-out* runs one partition per chunk with retries, and *merge* gets the outputs in chunk order.
- **J16.** A simple job's `run`, and a fan-out job's `split` and `merge`, are each one transaction, which everything they call joins. A chunk is not: its step runs in no transaction, and each of its reads and writes commits on its own, so no chunk holds a connection through its workload call. That is also what lets a resume skip the chunks that finished (J17).
- **J17.** A run and its history survive a restart. Resuming a failed fan-out job runs only the chunks with no output, and does not split again.
- **J18.** `Jobs` starts every run. The app sets `spring.batch.job.enabled: false`.

### Several instances

- **J19.** A lease per name, a row in `jobs_lease`, keeps a job or workflow to one instance. One conditional statement takes it, so of two instances racing, exactly one wins.
- **J20.** The running instance renews the lease every third of `windrunner.jobs.lease-ttl` (30s). It gives the lease back once the run and all its work have ended. A stopped run can end while a chunk is still in its workload call, and the lease is kept, and renewed, until that chunk ends too. On a graceful shutdown, an instance stops its runs and waits up to `lease-ttl` for their work to end, then gives their leases back. Work still going after that keeps its lease, which expires as if the instance had died.
- **J21.** A run whose lease expired is an orphan. The next start, resume or status of it marks it failed, with the reason, and any instance may then resume it. Nothing looks for orphans in the background.
- **J22.** Before saving a chunk's output, and before merging, a run must check that its instance still holds the lease, and stop if it does not.
- **J23.** Lease times come from the database's clock, and `expires_at` is stored with its time zone, so the instances' clocks and zones do not matter.

## 10. Workflows

- **F1.** A workflow is a bean in the app, not in a pair: `Workflow.named("nightly").then("a").thenSkippable("b").build()`. It runs its jobs in order, each for the workflow's business date.
- **F2.** When the app starts, `Workflow.check` must refuse, listing every problem at once, when:
  - two jobs share a name;
  - a job requires a name that is no job;
  - a workflow has the name of a job or another workflow;
  - a workflow runs no jobs, names a job that does not exist, or names a job twice;
  - a job comes before one it requires;
  - a job requires one the workflow may skip.
- **F3.** A job that fails stops the workflow, which ends `FAILED`. Resuming it, or starting it again for the date, starts at that job.
- **F4.** A skippable job that fails does not stop it. The workflow goes on, ends `COMPLETED_WITH_SKIPS`, and reports the skipped jobs. Running a skipped job alone later resumes that job's own run. The workflow's run stays `COMPLETED_WITH_SKIPS`.
- **F5.** A job that already succeeded for the date is not run again. A job that does not apply shows `NOT_APPLICABLE`. If no job applies, the workflow's run is `NOT_APPLICABLE`.
- **F6.** A finished workflow is not run again for the same date. Only a failed one resumes.
- **F7.** On Spring Batch, a workflow is a Spring Batch job with one step per job. Each step starts that job's own Spring Batch job and waits for it, so a job has one history whoever ran it. The workflow takes its own lease, and each job its own.
- **F8.** A `WorkflowRun` lists every job in order, each `WAITING`, `RUNNING`, `SUCCEEDED`, `NOT_APPLICABLE`, `SKIPPED` or `FAILED`, with the id of its own run.

### The jobs web API and the jobs UI

- **F9.** With `JobsApiConfiguration`, the app serves `JobsApi` ([§13](#13-endpoints)) over its `Jobs`, and the jobs UI at `/windrunner/jobs/`.
- **F10.** Unknown jobs, workflows and runs are 404. A run already going, one already finished for the date, a resume of a run that did not fail, and unmet requirements are 409. A missing `businessDate` is 400. Anything else is a bug, and answers 500. Every start answers 202. `limit` is held between 1 and 100.
- **F11.** The jobs UI lists workflows and jobs, starts a workflow or a job for a business date (yesterday by default), follows runs every second while one runs, resumes failed runs, and runs each skipped job alone for its date.

## 11. Workloads and fan-out

- **L1.** A workload is a pure function over one chunk: `Workload<I, O>` with a name, input and output types, and `apply`. Everything it uses comes in its input. Input and output must serialize to JSON with Jackson.
- **L2.** A workload is a `-workload` module in its pair's `lambdas/` folder. The pair rules keep Spring and the app out of it (§3).
- **L3.** `Fanout.run(workload, inputs)` runs the workload once per input, concurrently, and returns the outputs in input order. If any input fails, it throws `WorkloadFailedException` naming the workload and the input, and discards the other outputs.
- **L4.** `InProcessFanout` runs each input on a virtual thread, at most `parallelism` at once, the number of processors by default.
- **L5.** `WorkloadsConfiguration`'s `LambdaFanout` runs a workload in-process unless `windrunner.workloads.<name>.function` is set. With it set, each input is one Lambda invocation, at most `max-concurrency` (100) at once, and a function error becomes a failure of that input. It creates the Lambda client on first use.
- **L6.** `WorkloadHandler` is the Lambda entry point: it reads the input as JSON, applies the workload, and writes the output as JSON. There is no Spring in a function.
- **L7.** Only the app invokes a workload, through a fan-out job. Nothing outside the app triggers it, and it is not for request and response work ([ADR 0005](https://forgejo.ultima.sh/Ultima/windrunner/src/branch/main/docs/adr/0005-lambda-is-for-fan-out.md)).
- **L8.** A pair never calls `Fanout` itself. `Jobs` runs its fan-out job: chunks at most `windrunner.jobs.<job>.max-concurrency` (32) at once, a failing chunk tried `retries` (2) more times `retry-delay` (1s) apart.
- **L9.** A workload's name should be its artifactId, which is also the key of its settings and its Lambda function's name. A renamed workload silently runs in-process.
- **L10.** Naming `maven-shade-plugin` in a workload's build attaches an `-aws` jar for Lambda. The app depends on the plain jar.

## 12. Testing

- **T1.** The root pom splits tests: surefire runs everything but `*IntegratedTest`, and failsafe runs only those, in `verify`.
- **T2.** `@FeatureTest(Feature.class)` starts one pair with Spring Boot's auto-configuration, its real database (H2 when it is on the test classpath, with Flyway), its real web layer through `MockMvc`, and problem details on.
- **T3.** In a feature test, every interface in an `.api` package that a bean in an `.impl` package takes through a constructor or `@Bean` method, and that no bean provides, is a Mockito mock. Mocks call real default methods and are reset after each test. A bean the test provides wins.
- **T4.** Test configuration must be listed in `@FeatureTest`, after the pair's configuration class.
- **T5.** When the pair has jobs and the test declares no `Jobs`, the test gets an `InlineJobs`. It runs a job or workflow to the end in the call that starts it, on the caller's thread, with the test's `Fanout` or in-process. Its steps run in no transaction, and nothing survives a restart.
- **T6.** For each job a test's jobs require that the test does not have, `InlineJobs` has a `StandInJob` that does nothing and succeeds.
- **T7.** `ApiClients.over(mvc, Api.class)` and `ApiClients.over(url, Api.class)` build a client for an `@HttpExchange` interface, over MockMvc or a real port. A customizer, such as `ApiClients.basicAuth`, adjusts its builder.
- **T8.** Each app keeps its UI's contract in the UI's module, as `src/shared/api/openapi.json`. A test compares it with what the app publishes; when they differ, it writes the new contract into the file and fails ([ADR 0002](https://forgejo.ultima.sh/Ultima/windrunner/src/branch/main/docs/adr/0002-ui-types-come-from-a-committed-contract.md)). `sample-app` does this for the jobs UI.

## 13. Endpoints

What windrunner adds to an app's web API. Errors are problem details.

| Endpoint | | Answers |
|---|---|---|
| `GET /api/jobs` | every job, with its kind and what it requires | 200 |
| `GET /api/jobs/{name}/runs?limit=10` | a job's latest runs, newest first | 200, 404 |
| `POST /api/jobs/{name}/runs` `{"businessDate": "…"}` | run a job alone for a date, or resume its failed run | 202, 400, 404, 409 |
| `GET /api/job-runs/{id}` | one run of a job | 200, 404 |
| `POST /api/job-runs/{id}/resume` | resume a failed run | 202, 404, 409 |
| `GET /api/workflows` | every workflow, with its jobs in order | 200 |
| `GET /api/workflows/{name}/runs?limit=10` | a workflow's latest runs | 200, 404 |
| `POST /api/workflows/{name}/runs` `{"businessDate": "…"}` | start a workflow for a date, or resume its failed run | 202, 400, 404, 409 |
| `GET /api/workflow-runs/{id}` | one workflow run, job by job | 200, 404 |
| `POST /api/workflow-runs/{id}/resume` | resume a failed workflow run | 202, 404, 409 |
| `GET /api/integrations` | every integration, with its counts | 200 |
| `GET /api/integrations/{id}` | one integration | 200, 404 |
| `GET /api/integrations/{id}/exchanges?limit=20` | its latest exchanges, at most 200 | 200, 404 |
| `GET /v3/api-docs/{group}` | a UI's contract | 200 |
| `GET /windrunner/jobs/` | the jobs UI | 200 |

## 14. Settings

| Setting | Default | |
|---|---|---|
| `windrunner.web.api-packages` | none | the app's packages, where its `-api` records are (W4) |
| `windrunner.web.spa` | `false` | whether the app's UI at `/` routes in the browser (W8, W9) |
| `windrunner.jobs.lease-ttl` | `30s` | how long a lease outlives its last renewal (J20) |
| `windrunner.jobs.instance` | host, process id and a random suffix | this instance's name in leases and `runningOn` |
| `windrunner.jobs.<job>.max-concurrency` | `32` | a fan-out job's chunks at once |
| `windrunner.jobs.<job>.retries` | `2` | tries again of a failing chunk |
| `windrunner.jobs.<job>.retry-delay` | `1s` | wait between those tries |
| `windrunner.workloads.<workload>.function` | none | the Lambda function, name or ARN. Unset, in-process. |
| `windrunner.workloads.<workload>.max-concurrency` | `100` | Lambda invocations at once |
| `windrunner.aws.lambda.endpoint` | AWS's | another endpoint, such as LocalStack |
| `windrunner.jobs-web.role` | `JOBS_ADMIN` | the role the jobs web API and UI need (S6) |

## 15. UIs

- **U1.** A UI is a React app with three areas in `src/`: `app/`, the composition root; `features/<feature>/`, each with an `index.ts` as its public surface; and `shared/`, which knows no feature.
- **U2.** The `windrunner/boundaries` oxlint rule must fail the lint when `shared` imports anything but `shared`, a feature imports another feature other than through its `index.ts`, or anything but `app` imports from `app`. The `ui-lint` jar carries it at `windrunner/ui-lint/boundaries.ts`.
- **U3.** A UI never declares the web API's types by hand. `openapi-typescript` generates `contract.ts` from the committed `openapi.json`, so a changed record is a type error in the UI. `contract.ts` is not committed.
- **U4.** A UI is a Maven module of packaging `jar`. Its build downloads its own Node, runs `npm ci`, lint, build and tests, and writes into `target/classes/static`, or below it for a UI that is not at `/`.
- **U5.** The jobs UI is built to these rules, typed from the `jobs-ui` contract, with base `/windrunner/jobs/`.

## 16. Build, versions and releases

- **B1.** An app's root pom has `sh.ultima.windrunner:windrunner` as its parent. An app outside this repository gets it from the `ultima` organization's Maven registry at `https://forgejo.ultima.sh/api/packages/ultima/maven`, with a `read:package` token.
- **B2.** windrunner's version is written once, as `revision` in `.mvn/maven.config`. `main` is always the next release's `-SNAPSHOT`, and the flatten plugin resolves `${revision}` in published poms.
- **B3.** CI checks formatting (`mvnx fmt --check`). On a pull request it builds what changed and what depends on it. On `main` it builds and tests everything, the examples too, and publishes windrunner's modules as a snapshot.
- **B4.** A tag `v<major>.<minor>.<patch>` on `main` or a `release/` branch releases that version, after building and testing everything, with no commit. Before 1.0, a minor version is for anything an app has to change for, and a patch for fixes it gets without changes. [Releasing](Releasing) has the steps.
- **B5.** The examples (`shop`, `ledger`, `fleet`, `clinic`, `risk`, `sample-app`) build and test with windrunner, so a change that breaks one fails the build. None is published.

## Open questions

These are open issues. Each changes a rule above when it is decided.

| Issue | Question | Where it stands |
|---|---|---|
| [#5](https://forgejo.ultima.sh/Ultima/windrunner/issues/5) | Can a business date that succeeded run again, to restate it? | Open. Today J5 refuses it. |
| [#6](https://forgejo.ultima.sh/Ultima/windrunner/issues/6) | How does a fan-out job learn its business date? | ADR 0021 answers it: `split` and `merge` get a `Run` (J2). The issue can probably close. |
| [#8](https://forgejo.ultima.sh/Ultima/windrunner/issues/8) | Date ranges: requirements over a period, lookups by date, backfills | Partly done: `requiredDates` (J1) and `Jobs.status(job, date)` exist. Backfills over a range, and making range requirements visible to `Workflow.check` and the jobs UI, are open. |
| [#9](https://forgejo.ultima.sh/Ultima/windrunner/issues/9) | What starts a workflow: a schedule, chaining, a separate worker? | Open. Nothing starts one (§1). |
| [#11](https://forgejo.ultima.sh/Ultima/windrunner/issues/11) | Integrations: correlation ids, attempts, inbound de-duplication, less boilerplate | Open. An exchange is a summary and an outcome (N4). |
| [#12](https://forgejo.ultima.sh/Ultima/windrunner/issues/12) | Shared kernels: a module kind for shared types, schema names across pairs, single-value records | Open. Shared value types live in an `-api` with no `-impl`, and record names share one namespace (W5). |
| [#14](https://forgejo.ultima.sh/Ultima/windrunner/issues/14) | The web layer without jobs; catching a missing `api-packages` | The split is done: `jobs-web` (M2). Nothing yet notices a missing `windrunner.web.api-packages`. |

## Where the docs disagree with this page

Writing this page turned up two places where the guide still describes the `-impl` rule from before ADR 0019, which let an `-impl` depend only on `-api` modules, workloads and some of windrunner's modules:

- [Reference, *The pair rules*](https://forgejo.ultima.sh/Ultima/windrunner/src/branch/main/docs/guide/13-reference.md#the-pair-rules) lists what an `-impl` may depend on as `-api` modules, workloads, `workloads`, `jobs` and `test-support`.
- [Integrations, *Adding it to an app*](https://forgejo.ultima.sh/Ultima/windrunner/src/branch/main/docs/guide/07-integrations.md#adding-it-to-an-app) says an `-impl` may use nothing of windrunner beyond `workloads`, `jobs` and `test-support`.

The code, `PairRules`, bans only other `-impl` modules, as P3 says.

[Jobs, *Status*](https://forgejo.ultima.sh/Ultima/windrunner/src/branch/main/docs/guide/09-jobs.md#status) gives a run's state as `QUEUED`, `RUNNING`, `SUCCEEDED` or `FAILED`. `JobState` also has `NOT_APPLICABLE`, as J12 says.

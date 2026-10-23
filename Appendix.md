# windrunner specification: appendix

The [specification](Specification) says what windrunner does. This appendix gives the names and shapes an implementation needs to match, so that apps written against windrunner compile and its UIs keep working: every public type and signature, the HTTP interfaces, windrunner's own tables, the refusal messages, and the jobs UI's contract.

It is generated from `main` at commit `7450d97`, apart from §4, which is written by hand from the exceptions' sources. Where the specification and this appendix disagree, the appendix shows what the code does.

What it still leaves out, because the tests pin it down better than prose would:

- how `BatchJobs` lays runs out in Spring Batch, beyond J14 to J17;
- the root pom's plugin configuration and dependency versions;
- the jobs UI's screens, and the boundaries rule's messages.

For those, the tests in `batch-jobs`, `jobs`, `architecture-enforcer-test`, `jobs-ui` and `ui-lint` are the acceptance criteria.

## 1. Public Java API

For each published module, every public type with its public and protected members, as `javap -protected` prints them from the compiled classes. Names are shortened: `sh.ultima.windrunner.` is left off, as are `java.lang.`, `java.util.` and `java.time.`. A nested type is written `Outer.Inner`. Records leave out `equals`, `hashCode` and `toString`, and enums `values` and `valueOf`.

`javap` keeps no parameter names and no annotations. After each module's types come its records' declarations, from the sources, which give their components' names and say which may be null (JSpecify `@Nullable`). No package is `@NullMarked`, so nothing checks the rest. By convention, and in the published contract (W2), a component without `@Nullable` is never null.

### `workloads`

```java
public interface workloads.Fanout {
  public abstract <I, O> List<O> run(workloads.Workload<I, O>, List<I>);
  public abstract String placement(workloads.Workload<?, ?>);
}

public final class workloads.InProcessFanout implements workloads.Fanout {
  public workloads.InProcessFanout();
  public workloads.InProcessFanout(int);
  public <I, O> List<O> run(workloads.Workload<I, O>, List<I>);
  public String placement(workloads.Workload<?, ?>);
  public static <I, O> List<O> runConcurrently(String, List<I>, int, workloads.InProcessFanout.Step<I, O>);
}

public interface workloads.InProcessFanout.Step<I, O> {
  public abstract O apply(I) throws Exception;
}

public interface workloads.Workload<I, O> {
  public abstract String name();
  public abstract Class<I> inputType();
  public abstract Class<O> outputType();
  public abstract O apply(I);
}

public class workloads.WorkloadFailedException extends RuntimeException {
  public workloads.WorkloadFailedException(String, int, String, Throwable);
}

public abstract class workloads.WorkloadHandler<I, O> implements com.amazonaws.services.lambda.runtime.RequestStreamHandler {
  protected workloads.WorkloadHandler(workloads.Workload<I, O>);
  public void handleRequest(java.io.InputStream, java.io.OutputStream, com.amazonaws.services.lambda.runtime.Context);
}

```

### `lambda-fanout`

```java
public final class workloads.lambda.LambdaFanout implements workloads.Fanout {
  public workloads.lambda.LambdaFanout(org.springframework.core.env.Environment, Supplier<software.amazon.awssdk.services.lambda.LambdaClient>, tools.jackson.databind.json.JsonMapper, workloads.Fanout);
  public <I, O> List<O> run(workloads.Workload<I, O>, List<I>);
  public String placement(workloads.Workload<?, ?>);
}

public class workloads.lambda.WorkloadsConfiguration {
  public workloads.lambda.WorkloadsConfiguration();
}

```

### `jobs`

```java
public final class jobs.api.JobDefinition extends Record {
  public jobs.api.JobDefinition(String, String, List<String>);
  public String name();
  public String kind();
  public List<String> requires();
}

public final class jobs.api.JobResult extends Record {
  public jobs.api.JobResult(String, boolean, jobs.api.JobResult.State, Long, String);
  public String job();
  public boolean skippable();
  public jobs.api.JobResult.State state();
  public Long run();
  public String failure();
}

public final class jobs.api.JobResult.State extends Enum<jobs.api.JobResult.State> {
  public static final jobs.api.JobResult.State WAITING;
  public static final jobs.api.JobResult.State RUNNING;
  public static final jobs.api.JobResult.State SUCCEEDED;
  public static final jobs.api.JobResult.State NOT_APPLICABLE;
  public static final jobs.api.JobResult.State SKIPPED;
  public static final jobs.api.JobResult.State FAILED;
}

public final class jobs.api.JobRun extends Record {
  public jobs.api.JobRun(long, String, LocalDate, jobs.JobState, int, int, String, Instant, Instant, String, String);
  public static jobs.api.JobRun of(jobs.RunStatus);
  public long id();
  public String job();
  public LocalDate businessDate();
  public jobs.JobState state();
  public int chunksDone();
  public int chunksTotal();
  public String runsIn();
  public Instant submittedAt();
  public Instant finishedAt();
  public String failure();
  public String runningOn();
}

public interface jobs.api.JobsApi {
  public abstract List<jobs.api.JobDefinition> listJobs();
  public abstract List<jobs.api.JobRun> listJobRuns(String, int);
  public abstract jobs.api.JobRun runJob(String, jobs.api.NewRun);
  public abstract jobs.api.JobRun getJobRun(long);
  public abstract jobs.api.JobRun resumeJobRun(long);
  public abstract List<jobs.api.WorkflowDefinition> listWorkflows();
  public abstract List<jobs.api.WorkflowRun> listWorkflowRuns(String, int);
  public abstract jobs.api.WorkflowRun startWorkflow(String, jobs.api.NewRun);
  public abstract jobs.api.WorkflowRun getWorkflowRun(long);
  public abstract jobs.api.WorkflowRun resumeWorkflowRun(long);
}

public final class jobs.api.NewRun extends Record {
  public jobs.api.NewRun(LocalDate);
  public LocalDate businessDate();
}

public final class jobs.api.WorkflowDefinition extends Record {
  public jobs.api.WorkflowDefinition(String, List<jobs.api.WorkflowStep>);
  public String name();
  public List<jobs.api.WorkflowStep> jobs();
}

public final class jobs.api.WorkflowRun extends Record {
  public jobs.api.WorkflowRun(long, String, LocalDate, jobs.WorkflowState, List<jobs.api.JobResult>, Instant, Instant, String, String);
  public List<String> skipped();
  public long id();
  public String workflow();
  public LocalDate businessDate();
  public jobs.WorkflowState state();
  public List<jobs.api.JobResult> jobs();
  public Instant startedAt();
  public Instant finishedAt();
  public String failure();
  public String runningOn();
}

public final class jobs.api.WorkflowStep extends Record {
  public jobs.api.WorkflowStep(String, boolean);
  public String job();
  public boolean skippable();
}

public final class jobs.BusinessDate extends Record {
  public jobs.BusinessDate(LocalDate);
  public static jobs.BusinessDate of(LocalDate);
  public LocalDate value();
}

public interface jobs.FanoutJob<I, O> extends jobs.Job {
  public abstract List<I> split(jobs.Run);
  public abstract workloads.Workload<I, O> workload();
  public abstract void merge(jobs.Run, List<O>);
}

public final class jobs.InlineJobs implements jobs.Jobs {
  public jobs.InlineJobs(workloads.Fanout);
  public jobs.InlineJobs(workloads.Fanout, List<? extends jobs.Job>, List<jobs.Workflow>);
  public synchronized jobs.RunId submit(jobs.FanoutJob<?, ?>);
  public synchronized jobs.RunId run(String, jobs.BusinessDate);
  public synchronized jobs.RunId start(String, jobs.BusinessDate);
  public synchronized jobs.RunId resume(jobs.RunId);
  public jobs.RunStatus status(jobs.RunId);
  public Optional<jobs.RunStatus> status(String, jobs.BusinessDate);
  public List<jobs.RunStatus> recent(String, int);
  public jobs.api.WorkflowRun workflowRun(jobs.RunId);
  public List<jobs.api.WorkflowRun> recentWorkflowRuns(String, int);
  public List<jobs.Job> jobs();
  public List<jobs.Workflow> workflows();
}

public interface jobs.Job {
  public abstract String name();
  public default Set<String> requires();
  public default Set<jobs.BusinessDate> requiredDates(String, jobs.BusinessDate);
  public default boolean appliesOn(jobs.BusinessDate);
}

public class jobs.JobAlreadyRunningException extends RuntimeException {
  public jobs.JobAlreadyRunningException(String, jobs.RunId, String);
}

public interface jobs.Jobs {
  public abstract jobs.RunId submit(jobs.FanoutJob<?, ?>);
  public abstract jobs.RunId run(String, jobs.BusinessDate);
  public abstract jobs.RunId start(String, jobs.BusinessDate);
  public abstract jobs.RunId resume(jobs.RunId);
  public abstract jobs.RunStatus status(jobs.RunId);
  public abstract Optional<jobs.RunStatus> status(String, jobs.BusinessDate);
  public abstract List<jobs.RunStatus> recent(String, int);
  public abstract jobs.api.WorkflowRun workflowRun(jobs.RunId);
  public abstract List<jobs.api.WorkflowRun> recentWorkflowRuns(String, int);
  public abstract List<jobs.Job> jobs();
  public abstract List<jobs.Workflow> workflows();
}

public final class jobs.JobState extends Enum<jobs.JobState> {
  public static final jobs.JobState QUEUED;
  public static final jobs.JobState RUNNING;
  public static final jobs.JobState SUCCEEDED;
  public static final jobs.JobState NOT_APPLICABLE;
  public static final jobs.JobState FAILED;
  public boolean finished();
  public boolean done();
}

public class jobs.NoSuchJobException extends RuntimeException {
  public jobs.NoSuchJobException(String, String);
}

public class jobs.RequirementsNotMetException extends RuntimeException {
  public jobs.RequirementsNotMetException(String, jobs.BusinessDate, List<String>);
  public jobs.RequirementsNotMetException(String, jobs.BusinessDate, Map<String, ? extends Collection<jobs.BusinessDate>>);
}

public final class jobs.Run extends Record {
  public jobs.Run(jobs.RunId, jobs.BusinessDate);
  public jobs.RunId id();
  public jobs.BusinessDate businessDate();
}

public final class jobs.RunId extends Record {
  public jobs.RunId(long);
  public long value();
}

public class jobs.RunNotFoundException extends RuntimeException {
  public jobs.RunNotFoundException(jobs.RunId);
}

public final class jobs.RunPolicies {
  public jobs.RunPolicies(jobs.RunPolicies.History);
  public jobs.RunPolicies.Decision decide(jobs.Job, jobs.BusinessDate);
  public jobs.RunPolicies.Decision decideAlone(jobs.Job, jobs.BusinessDate);
  public static jobs.api.JobResult.State result(jobs.Workflow.Entry, String, jobs.JobState);
  public static jobs.WorkflowState finished(List<jobs.api.JobResult>);
  public static boolean keepsOnResume(jobs.api.JobResult);
  public static jobs.RunRefusedException alreadyRan(String, jobs.BusinessDate, long);
}

public interface jobs.RunPolicies.Decision {
}

public final class jobs.RunPolicies.Decision.Blocked extends Record implements jobs.RunPolicies.Decision {
  public jobs.RunPolicies.Decision.Blocked(jobs.RequirementsNotMetException);
  public jobs.RequirementsNotMetException refusal();
}

public final class jobs.RunPolicies.Decision.Done extends Record implements jobs.RunPolicies.Decision {
  public jobs.RunPolicies.Decision.Done(jobs.RunPolicies.PastRun);
  public jobs.RunPolicies.PastRun run();
}

public final class jobs.RunPolicies.Decision.Launch extends Record implements jobs.RunPolicies.Decision {
  public jobs.RunPolicies.Decision.Launch(Optional<jobs.RunPolicies.PastRun>);
  public Optional<jobs.RunPolicies.PastRun> previous();
}

public final class jobs.RunPolicies.Decision.NotApplicable extends Record implements jobs.RunPolicies.Decision {
  public jobs.RunPolicies.Decision.NotApplicable();
}

public interface jobs.RunPolicies.History {
  public abstract Optional<jobs.RunPolicies.PastRun> find(String, jobs.BusinessDate);
}

public final class jobs.RunPolicies.PastRun extends Record {
  public jobs.RunPolicies.PastRun(long, jobs.JobState);
  public long id();
  public jobs.JobState state();
}

public class jobs.RunRefusedException extends RuntimeException {
  public jobs.RunRefusedException(String);
}

public final class jobs.RunStatus extends Record {
  public jobs.RunStatus(jobs.RunId, String, jobs.JobState, int, int, String, Instant, Instant, String, String, jobs.BusinessDate);
  public jobs.RunId id();
  public String name();
  public jobs.JobState state();
  public int chunksDone();
  public int chunksTotal();
  public String runsIn();
  public Instant submittedAt();
  public Instant finishedAt();
  public String failure();
  public String runningOn();
  public jobs.BusinessDate businessDate();
}

public interface jobs.SimpleJob extends jobs.Job {
  public abstract void run(jobs.BusinessDate);
}

public final class jobs.Workflow extends Record {
  public jobs.Workflow(String, List<jobs.Workflow.Entry>);
  public static jobs.Workflow.Builder named(String);
  public static void check(Collection<? extends jobs.Job>, Collection<jobs.Workflow>);
  public String name();
  public List<jobs.Workflow.Entry> jobs();
}

public final class jobs.Workflow.Builder {
  public jobs.Workflow.Builder then(String);
  public jobs.Workflow.Builder thenSkippable(String);
  public jobs.Workflow build();
}

public final class jobs.Workflow.Entry extends Record {
  public jobs.Workflow.Entry(String, boolean);
  public String job();
  public boolean skippable();
}

public class jobs.WorkflowException extends IllegalStateException {
  public jobs.WorkflowException(List<String>);
  public List<String> problems();
}

public final class jobs.WorkflowState extends Enum<jobs.WorkflowState> {
  public static final jobs.WorkflowState QUEUED;
  public static final jobs.WorkflowState RUNNING;
  public static final jobs.WorkflowState SUCCEEDED;
  public static final jobs.WorkflowState COMPLETED_WITH_SKIPS;
  public static final jobs.WorkflowState NOT_APPLICABLE;
  public static final jobs.WorkflowState FAILED;
  public boolean finished();
}

```

Its records as declared, with their components' names and `@Nullable`:

```java
public record JobDefinition(String name, String kind, List<String> requires) {}
public record JobResult(String job, boolean skippable, State state, @Nullable Long run, @Nullable String failure) {}
public record JobRun(long id, String job, @Nullable LocalDate businessDate, JobState state, int chunksDone,
        int chunksTotal, String runsIn, Instant submittedAt, @Nullable Instant finishedAt, @Nullable String failure,
        @Nullable String runningOn) {}
public record NewRun(LocalDate businessDate) {}
public record WorkflowDefinition(String name, List<WorkflowStep> jobs) {}
public record WorkflowRun(long id, String workflow, LocalDate businessDate, WorkflowState state, List<JobResult> jobs,
        Instant startedAt, @Nullable Instant finishedAt, @Nullable String failure, @Nullable String runningOn) {}
public record WorkflowStep(String job, boolean skippable) {}
public record BusinessDate(LocalDate value) {}
public record RunId(long value) {}
public record Run(RunId id, @Nullable BusinessDate businessDate) {}
public record RunStatus(RunId id, String name, JobState state, int chunksDone, int chunksTotal, String runsIn,
        Instant submittedAt, @Nullable Instant finishedAt, @Nullable String failure, @Nullable String runningOn,
        @Nullable BusinessDate businessDate) {}
public record Workflow(String name, List<Entry> jobs) {}
```

### `batch-jobs`

```java
public final class jobs.batch.BatchJobs implements jobs.Jobs,org.springframework.beans.factory.DisposableBean {
  public synchronized jobs.RunId submit(jobs.FanoutJob<?, ?>);
  public synchronized jobs.RunId run(String, jobs.BusinessDate);
  public synchronized jobs.RunId start(String, jobs.BusinessDate);
  public synchronized jobs.RunId resume(jobs.RunId);
  public jobs.RunStatus status(jobs.RunId);
  public Optional<jobs.RunStatus> status(String, jobs.BusinessDate);
  public List<jobs.RunStatus> recent(String, int);
  public jobs.api.WorkflowRun workflowRun(jobs.RunId);
  public List<jobs.api.WorkflowRun> recentWorkflowRuns(String, int);
  public List<jobs.Job> jobs();
  public List<jobs.Workflow> workflows();
  public void destroy();
}

public class jobs.batch.BatchJobsConfiguration {
  public jobs.batch.BatchJobsConfiguration();
}

```

### `events`

```java
public final class events.EventDelivery {
  public int outstanding();
  public void awaitDelivered(Duration);
}

public class events.EventsConfiguration {
  public events.EventsConfiguration();
}

```

### `security`

```java
public class security.SecurityConfiguration {
  public security.SecurityConfiguration();
}

public final class security.SystemCaller {
  public static final String ROLE;
  public static final String NAME;
  public static org.springframework.security.core.Authentication authentication();
  public static boolean isCurrent();
  public static <T> T call(Supplier<T>);
  public static void run(Runnable);
}

```

### `integration-api`

```java
public final class integration.api.Direction extends Enum<integration.api.Direction> {
  public static final integration.api.Direction INBOUND;
  public static final integration.api.Direction OUTBOUND;
}

public final class integration.api.Exchange extends Record {
  public integration.api.Exchange(long, String, integration.api.Outcome, String, Instant);
  public long id();
  public String integrationId();
  public integration.api.Outcome outcome();
  public String summary();
  public Instant at();
}

public interface integration.api.ExchangeLog {
  public abstract void record(String, integration.api.Outcome, String);
  public default <T> T track(String, String, Supplier<T>);
}

public interface integration.api.Integration {
  public abstract String id();
  public abstract String name();
  public abstract String externalSystem();
  public abstract integration.api.Direction direction();
  public abstract String description();
  public default Map<String, String> settings();
}

public class integration.api.IntegrationNotFoundException extends org.springframework.web.ErrorResponseException {
  public integration.api.IntegrationNotFoundException(String);
  public String getMessage();
}

public interface integration.api.IntegrationsApi {
  public abstract List<integration.api.IntegrationStatus> listIntegrations();
  public abstract integration.api.IntegrationStatus getIntegration(String);
  public abstract List<integration.api.Exchange> listExchanges(String, int);
}

public final class integration.api.IntegrationStatus extends Record {
  public integration.api.IntegrationStatus(String, String, String, integration.api.Direction, String, Map<String, String>, long, long, Instant, integration.api.Outcome);
  public String id();
  public String name();
  public String externalSystem();
  public integration.api.Direction direction();
  public String description();
  public Map<String, String> settings();
  public long succeeded();
  public long failed();
  public Instant lastExchangeAt();
  public integration.api.Outcome lastOutcome();
}

public final class integration.api.Outcome extends Enum<integration.api.Outcome> {
  public static final integration.api.Outcome SUCCEEDED;
  public static final integration.api.Outcome FAILED;
}

```

Its records as declared, with their components' names and `@Nullable`:

```java
public record Exchange(long id, String integrationId, Outcome outcome, String summary, Instant at) {}
public record IntegrationStatus(String id, String name, String externalSystem, Direction direction, String description,
        Map<String, String> settings, long succeeded, long failed, @Nullable Instant lastExchangeAt,
        @Nullable Outcome lastOutcome) {}
```

### `integration-impl`

```java
public class integration.impl.IntegrationCore {
  public integration.impl.IntegrationCore();
}

```

### `web`

```java
public final class web.Ui extends Record {
  public web.Ui(String);
  public String path();
}

public class web.WebConfiguration {
  public web.WebConfiguration();
}

```

Its records as declared, with their components' names and `@Nullable`:

```java
public record Ui(String path) {}
```

### `jobs-web`

```java
public class jobs.web.JobsApiConfiguration {
  public jobs.web.JobsApiConfiguration();
}

```

### `test-support`

```java
public final class testsupport.ApiClients {
  public static <T> T over(org.springframework.test.web.servlet.MockMvc, Class<T>);
  public static <T> T over(org.springframework.test.web.servlet.MockMvc, Class<T>, Consumer<org.springframework.web.client.RestClient.Builder>);
  public static <T> T over(String, Class<T>);
  public static <T> T over(String, Class<T>, Consumer<org.springframework.web.client.RestClient.Builder>);
  public static Consumer<org.springframework.web.client.RestClient.Builder> basicAuth(String, String);
}

public interface testsupport.FeatureTest extends java.lang.annotation.Annotation {
  public abstract Class<?>[] value();
}

public class testsupport.FeatureTestApplication {
  public testsupport.FeatureTestApplication();
}

public final class testsupport.StandInJob extends Record implements jobs.SimpleJob {
  public testsupport.StandInJob(String);
  public void run(jobs.BusinessDate);
  public static List<jobs.Job> around(List<? extends jobs.Job>);
  public String name();
}

```

Its records as declared, with their components' names and `@Nullable`:

```java
public record StandInJob(String name) implements SimpleJob {}
```

### `architecture-enforcer`

```java
public class rules.PairRules extends org.apache.maven.enforcer.rule.api.AbstractEnforcerRule {
  public rules.PairRules(org.apache.maven.execution.MavenSession, javax.inject.Provider<org.apache.maven.enforcer.rules.dependency.BannedDependencies>);
  public void execute() throws org.apache.maven.enforcer.rule.api.EnforcerRuleException;
}

public class rules.WindrunnerStandsAlone extends org.apache.maven.enforcer.rule.api.AbstractEnforcerRule {
  public rules.WindrunnerStandsAlone(org.apache.maven.execution.MavenSession);
  public void execute() throws org.apache.maven.enforcer.rule.api.EnforcerRuleException;
}

```

## 2. The HTTP interfaces, as declared

`javap` drops the mappings, so here are windrunner's two `@HttpExchange` interfaces from their sources.

### `JobsApi` (`jobs`)

```java
@HttpExchange("/api")
public interface JobsApi {
    /** Every job, with what it requires. */
    @GetExchange("/jobs")
    List<JobDefinition> listJobs();

    /** The latest runs of a job, newest first. Answers 404 for an unknown job. */
    @GetExchange("/jobs/{name}/runs")
    List<JobRun> listJobRuns(@PathVariable String name, @RequestParam(defaultValue = "10") int limit);

    /**
     * Runs one job for a business date and answers at once (202). Resumes the run for that date if it failed. Answers
     * 409 if the job is running, already succeeded for that date, or a job it requires has not succeeded for it.
     */
    @PostExchange("/jobs/{name}/runs")
    JobRun runJob(@PathVariable String name, @RequestBody NewRun run);

    /** Answers 404 for an unknown run. */
    @GetExchange("/job-runs/{id}")
    JobRun getJobRun(@PathVariable long id);

    /** Resumes a failed run from where it stopped. Answers 409 if it did not fail. */
    @PostExchange("/job-runs/{id}/resume")
    JobRun resumeJobRun(@PathVariable long id);

    /** Every workflow, with its jobs in order. */
    @GetExchange("/workflows")
    List<WorkflowDefinition> listWorkflows();

    /** The latest runs of a workflow, newest first. Answers 404 for an unknown workflow. */
    @GetExchange("/workflows/{name}/runs")
    List<WorkflowRun> listWorkflowRuns(@PathVariable String name, @RequestParam(defaultValue = "10") int limit);

    /**
     * Starts a workflow for a business date and answers at once (202). Resumes the run for that date if it failed.
     * Answers 409 if it is running or already finished for that date.
     */
    @PostExchange("/workflows/{name}/runs")
    WorkflowRun startWorkflow(@PathVariable String name, @RequestBody NewRun run);

    /** Answers 404 for an unknown run. */
    @GetExchange("/workflow-runs/{id}")
    WorkflowRun getWorkflowRun(@PathVariable long id);

    /** Resumes a failed workflow run from the job that failed. Answers 409 if it did not fail. */
    @PostExchange("/workflow-runs/{id}/resume")
    WorkflowRun resumeWorkflowRun(@PathVariable long id);
}
```

### `IntegrationsApi` (`integration-api`)

```java
@HttpExchange("/api/integrations")
public interface IntegrationsApi {
    @GetExchange
    List<IntegrationStatus> listIntegrations();

    /** Answers 404 for an unknown id. */
    @GetExchange("/{id}")
    IntegrationStatus getIntegration(@PathVariable String id);

    /** The integration's most recent exchanges, newest first. */
    @GetExchange("/{id}/exchanges")
    List<Exchange> listExchanges(@PathVariable String id, @RequestParam(defaultValue = "20") int limit);
}
```

## 3. Tables

windrunner's own tables come from Flyway migrations in its modules' `src/main/resources/db/migration`. They run with the app's own migrations, by timestamp (I4). Spring Batch's tables come from `spring.batch.jdbc.initialize-schema`, and `event_publication` from Spring Modulith's schema initialization (E6).

### `V2026_10_17_1600__create_jobs_chunk.sql` (`batch-jobs`)

```sql
create table jobs_chunk (
    job_id  bigint        not null,
    chunk   int           not null,
    input   clob          not null,
    output  clob,
    failure varchar(1000),
    primary key (job_id, chunk)
);
```

### `V2026_10_17_1800__create_jobs_lease.sql` (`batch-jobs`)

```sql
-- Who runs the job of a name, until when. One row per job name; see JobLeases.
create table jobs_lease (
    job_name   varchar(100) primary key,
    holder     varchar(200) not null,
    job_id     bigint,
    expires_at timestamp    not null
);

-- Why a job stopped, when no chunk says: its instance died, or it lost its lease.
create table jobs_note (
    job_id  bigint        primary key,
    failure varchar(1000) not null
);
```

### `V2026_10_22_1200__jobs_lease_expiry_with_time_zone.sql` (`batch-jobs`)

```sql
-- expires_at had no time zone, so the JDBC driver read and wrote it in each instance's own zone: two instances in
-- different zones, or one across a daylight saving change, saw the same lease expire hours apart. The values there
-- convert in the zone of the instance that runs this migration; a lease lasts seconds, so that is close enough.
alter table jobs_lease alter column expires_at set data type timestamp with time zone;
```

### `V2026_10_17_1300__create_integration_exchange.sql` (`integration-impl`)

```sql
create table integration_exchange (
    id             bigint generated by default as identity primary key,
    integration_id varchar(64)  not null,
    outcome        varchar(16)  not null,
    summary        varchar(500) not null,
    at             timestamp    not null
);

create index integration_exchange_by_integration on integration_exchange (integration_id, id);
```

## 4. Refusal messages

The jobs web API hands an exception's message to the caller as the problem detail, and the jobs UI shows it as is. Tests check some of them. In these templates, `<job>` and `<workflow>` are names, `<date>` is ISO (`2026-10-16`), `<id>` is a run id, and `<instance>` is `windrunner.jobs.instance`.

| Thrown by | Message |
|---|---|
| `NoSuchJobException` | `There is no job called <job>`, `There is no workflow called <workflow>` |
| `RunNotFoundException` | `No run <id>` |
| `JobAlreadyRunningException` | `A <job> job is already running: job <id>, on <instance>`; without `: job <id>` when the lease has no run yet |
| `RequirementsNotMetException`, all for the job's own date | `<job> requires <a>, <b> to have succeeded for <date>, which have not`, or `…, which has not` for one |
| `RequirementsNotMetException`, other dates | `<job> requires <a> for <date>, <date>; <b> for <date> to have succeeded, which have not`. Jobs sort by name and dates in order. |
| `RunRefusedException`, a job done for its date | `<job> already succeeded for <date>, in run <id>`, or `<job> already did not apply to <date>, in run <id>` |
| `RunRefusedException`, a workflow that finished for its date | `<workflow> already ran for <date>, in run <id>` |
| `RunRefusedException`, resuming a run that did not fail | `Run <id> is <state>, not failed` |
| `WorkflowException` | `The workflows do not fit the jobs:` and one line per problem, each `  - ` and the problem's text from F2's list, in the form the [guide](https://forgejo.ultima.sh/Ultima/windrunner/src/branch/main/docs/guide/10-workflows.md#what-the-app-checks-when-it-starts) gives |
| `IllegalArgumentException`, `BusinessDate` of null | `A business date needs a date` |
| `JobsController`, a body without `businessDate` (400) | `A run needs a businessDate, such as 2026-10-16` |

J13 asks both `Jobs` for the same rules and exceptions, and they keep to that, but they word two refusals differently. A caller that matches on the message sees the difference:

| Refusal | `BatchJobs` | `InlineJobs` |
|---|---|---|
| resuming a run that did not fail | `<state>` is Spring Batch's status, such as `COMPLETED` | `<state>` is a `JobState`, such as `SUCCEEDED` |
| submitting a fan-out job that is not registered | `<job> is not a FanoutJob bean, so it cannot be submitted` | `<job> is not one of this Jobs' jobs, so it cannot be submitted` |

`BatchJobs` has one more form, `Run <id> of <name> is <status>, not failed`, for a run of a name and date whose last execution neither failed nor stopped, once `RunPolicies` has let the start through.

## 5. The jobs UI's contract

The OpenAPI contract the jobs UI is typed from, `/v3/api-docs/jobs-ui`, as `sample-app` publishes it and `windrunner/jobs-ui/src/shared/api/openapi.json` keeps it (T8). It gives the jobs web API's JSON field names, which fields are required, which may be null, and the enums' values.

<details>
<summary>openapi.json</summary>

```json
{
  "components" : {
    "schemas" : {
      "JobDefinition" : {
        "properties" : {
          "kind" : {
            "type" : "string"
          },
          "name" : {
            "type" : "string"
          },
          "requires" : {
            "items" : {
              "type" : "string"
            },
            "type" : "array"
          }
        },
        "required" : [ "kind", "name", "requires" ],
        "type" : "object"
      },
      "JobResult" : {
        "properties" : {
          "failure" : {
            "type" : [ "string", "null" ]
          },
          "job" : {
            "type" : "string"
          },
          "run" : {
            "format" : "int64",
            "type" : [ "integer", "null" ]
          },
          "skippable" : {
            "type" : "boolean"
          },
          "state" : {
            "enum" : [ "WAITING", "RUNNING", "SUCCEEDED", "NOT_APPLICABLE", "SKIPPED", "FAILED" ],
            "type" : "string"
          }
        },
        "required" : [ "failure", "job", "run", "skippable", "state" ],
        "type" : "object"
      },
      "JobRun" : {
        "properties" : {
          "businessDate" : {
            "format" : "date",
            "type" : [ "string", "null" ]
          },
          "chunksDone" : {
            "format" : "int32",
            "type" : "integer"
          },
          "chunksTotal" : {
            "format" : "int32",
            "type" : "integer"
          },
          "failure" : {
            "type" : [ "string", "null" ]
          },
          "finishedAt" : {
            "format" : "date-time",
            "type" : [ "string", "null" ]
          },
          "id" : {
            "format" : "int64",
            "type" : "integer"
          },
          "job" : {
            "type" : "string"
          },
          "runningOn" : {
            "type" : [ "string", "null" ]
          },
          "runsIn" : {
            "type" : "string"
          },
          "state" : {
            "enum" : [ "QUEUED", "RUNNING", "SUCCEEDED", "NOT_APPLICABLE", "FAILED" ],
            "type" : "string"
          },
          "submittedAt" : {
            "format" : "date-time",
            "type" : "string"
          }
        },
        "required" : [ "businessDate", "chunksDone", "chunksTotal", "failure", "finishedAt", "id", "job", "runningOn", "runsIn", "state", "submittedAt" ],
        "type" : "object"
      },
      "NewRun" : {
        "properties" : {
          "businessDate" : {
            "format" : "date",
            "type" : "string"
          }
        },
        "required" : [ "businessDate" ],
        "type" : "object"
      },
      "ProblemDetail" : {
        "properties" : {
          "detail" : {
            "type" : "string"
          },
          "instance" : {
            "type" : "string"
          },
          "status" : {
            "type" : "integer"
          },
          "title" : {
            "type" : "string"
          },
          "type" : {
            "type" : "string"
          }
        },
        "type" : "object"
      },
      "WorkflowDefinition" : {
        "properties" : {
          "jobs" : {
            "items" : {
              "$ref" : "#/components/schemas/WorkflowStep"
            },
            "type" : "array"
          },
          "name" : {
            "type" : "string"
          }
        },
        "required" : [ "jobs", "name" ],
        "type" : "object"
      },
      "WorkflowRun" : {
        "properties" : {
          "businessDate" : {
            "format" : "date",
            "type" : "string"
          },
          "failure" : {
            "type" : [ "string", "null" ]
          },
          "finishedAt" : {
            "format" : "date-time",
            "type" : [ "string", "null" ]
          },
          "id" : {
            "format" : "int64",
            "type" : "integer"
          },
          "jobs" : {
            "items" : {
              "$ref" : "#/components/schemas/JobResult"
            },
            "type" : "array"
          },
          "runningOn" : {
            "type" : [ "string", "null" ]
          },
          "startedAt" : {
            "format" : "date-time",
            "type" : "string"
          },
          "state" : {
            "enum" : [ "QUEUED", "RUNNING", "SUCCEEDED", "COMPLETED_WITH_SKIPS", "NOT_APPLICABLE", "FAILED" ],
            "type" : "string"
          },
          "workflow" : {
            "type" : "string"
          }
        },
        "required" : [ "businessDate", "failure", "finishedAt", "id", "jobs", "runningOn", "startedAt", "state", "workflow" ],
        "type" : "object"
      },
      "WorkflowStep" : {
        "properties" : {
          "job" : {
            "type" : "string"
          },
          "skippable" : {
            "type" : "boolean"
          }
        },
        "required" : [ "job", "skippable" ],
        "type" : "object"
      }
    }
  },
  "info" : {
    "title" : "OpenAPI definition",
    "version" : "v0"
  },
  "openapi" : "3.1.0",
  "paths" : {
    "/api/job-runs/{id}" : {
      "get" : {
        "operationId" : "getJobRun",
        "parameters" : [ {
          "in" : "path",
          "name" : "id",
          "required" : true,
          "schema" : {
            "format" : "int64",
            "type" : "integer"
          }
        } ],
        "responses" : {
          "200" : {
            "content" : {
              "application/json" : {
                "schema" : {
                  "$ref" : "#/components/schemas/JobRun"
                }
              }
            },
            "description" : "OK"
          },
          "default" : {
            "content" : {
              "application/problem+json" : {
                "schema" : {
                  "$ref" : "#/components/schemas/ProblemDetail"
                }
              }
            },
            "description" : "A problem detail (RFC 9457)"
          }
        },
        "tags" : [ "jobs-controller" ]
      }
    },
    "/api/job-runs/{id}/resume" : {
      "post" : {
        "operationId" : "resumeJobRun",
        "parameters" : [ {
          "in" : "path",
          "name" : "id",
          "required" : true,
          "schema" : {
            "format" : "int64",
            "type" : "integer"
          }
        } ],
        "responses" : {
          "202" : {
            "content" : {
              "application/json" : {
                "schema" : {
                  "$ref" : "#/components/schemas/JobRun"
                }
              }
            },
            "description" : "Accepted"
          },
          "default" : {
            "content" : {
              "application/problem+json" : {
                "schema" : {
                  "$ref" : "#/components/schemas/ProblemDetail"
                }
              }
            },
            "description" : "A problem detail (RFC 9457)"
          }
        },
        "tags" : [ "jobs-controller" ]
      }
    },
    "/api/jobs" : {
      "get" : {
        "operationId" : "listJobs",
        "responses" : {
          "200" : {
            "content" : {
              "application/json" : {
                "schema" : {
                  "items" : {
                    "$ref" : "#/components/schemas/JobDefinition"
                  },
                  "type" : "array"
                }
              }
            },
            "description" : "OK"
          },
          "default" : {
            "content" : {
              "application/problem+json" : {
                "schema" : {
                  "$ref" : "#/components/schemas/ProblemDetail"
                }
              }
            },
            "description" : "A problem detail (RFC 9457)"
          }
        },
        "tags" : [ "jobs-controller" ]
      }
    },
    "/api/jobs/{name}/runs" : {
      "get" : {
        "operationId" : "listJobRuns",
        "parameters" : [ {
          "in" : "path",
          "name" : "name",
          "required" : true,
          "schema" : {
            "type" : "string"
          }
        }, {
          "in" : "query",
          "name" : "limit",
          "required" : false,
          "schema" : {
            "default" : 10,
            "format" : "int32",
            "type" : "integer"
          }
        } ],
        "responses" : {
          "200" : {
            "content" : {
              "application/json" : {
                "schema" : {
                  "items" : {
                    "$ref" : "#/components/schemas/JobRun"
                  },
                  "type" : "array"
                }
              }
            },
            "description" : "OK"
          },
          "default" : {
            "content" : {
              "application/problem+json" : {
                "schema" : {
                  "$ref" : "#/components/schemas/ProblemDetail"
                }
              }
            },
            "description" : "A problem detail (RFC 9457)"
          }
        },
        "tags" : [ "jobs-controller" ]
      },
      "post" : {
        "operationId" : "runJob",
        "parameters" : [ {
          "in" : "path",
          "name" : "name",
          "required" : true,
          "schema" : {
            "type" : "string"
          }
        } ],
        "requestBody" : {
          "content" : {
            "application/json" : {
              "schema" : {
                "$ref" : "#/components/schemas/NewRun"
              }
            }
          },
          "required" : true
        },
        "responses" : {
          "202" : {
            "content" : {
              "application/json" : {
                "schema" : {
                  "$ref" : "#/components/schemas/JobRun"
                }
              }
            },
            "description" : "Accepted"
          },
          "default" : {
            "content" : {
              "application/problem+json" : {
                "schema" : {
                  "$ref" : "#/components/schemas/ProblemDetail"
                }
              }
            },
            "description" : "A problem detail (RFC 9457)"
          }
        },
        "tags" : [ "jobs-controller" ]
      }
    },
    "/api/workflow-runs/{id}" : {
      "get" : {
        "operationId" : "getWorkflowRun",
        "parameters" : [ {
          "in" : "path",
          "name" : "id",
          "required" : true,
          "schema" : {
            "format" : "int64",
            "type" : "integer"
          }
        } ],
        "responses" : {
          "200" : {
            "content" : {
              "application/json" : {
                "schema" : {
                  "$ref" : "#/components/schemas/WorkflowRun"
                }
              }
            },
            "description" : "OK"
          },
          "default" : {
            "content" : {
              "application/problem+json" : {
                "schema" : {
                  "$ref" : "#/components/schemas/ProblemDetail"
                }
              }
            },
            "description" : "A problem detail (RFC 9457)"
          }
        },
        "tags" : [ "jobs-controller" ]
      }
    },
    "/api/workflow-runs/{id}/resume" : {
      "post" : {
        "operationId" : "resumeWorkflowRun",
        "parameters" : [ {
          "in" : "path",
          "name" : "id",
          "required" : true,
          "schema" : {
            "format" : "int64",
            "type" : "integer"
          }
        } ],
        "responses" : {
          "202" : {
            "content" : {
              "application/json" : {
                "schema" : {
                  "$ref" : "#/components/schemas/WorkflowRun"
                }
              }
            },
            "description" : "Accepted"
          },
          "default" : {
            "content" : {
              "application/problem+json" : {
                "schema" : {
                  "$ref" : "#/components/schemas/ProblemDetail"
                }
              }
            },
            "description" : "A problem detail (RFC 9457)"
          }
        },
        "tags" : [ "jobs-controller" ]
      }
    },
    "/api/workflows" : {
      "get" : {
        "operationId" : "listWorkflows",
        "responses" : {
          "200" : {
            "content" : {
              "application/json" : {
                "schema" : {
                  "items" : {
                    "$ref" : "#/components/schemas/WorkflowDefinition"
                  },
                  "type" : "array"
                }
              }
            },
            "description" : "OK"
          },
          "default" : {
            "content" : {
              "application/problem+json" : {
                "schema" : {
                  "$ref" : "#/components/schemas/ProblemDetail"
                }
              }
            },
            "description" : "A problem detail (RFC 9457)"
          }
        },
        "tags" : [ "jobs-controller" ]
      }
    },
    "/api/workflows/{name}/runs" : {
      "get" : {
        "operationId" : "listWorkflowRuns",
        "parameters" : [ {
          "in" : "path",
          "name" : "name",
          "required" : true,
          "schema" : {
            "type" : "string"
          }
        }, {
          "in" : "query",
          "name" : "limit",
          "required" : false,
          "schema" : {
            "default" : 10,
            "format" : "int32",
            "type" : "integer"
          }
        } ],
        "responses" : {
          "200" : {
            "content" : {
              "application/json" : {
                "schema" : {
                  "items" : {
                    "$ref" : "#/components/schemas/WorkflowRun"
                  },
                  "type" : "array"
                }
              }
            },
            "description" : "OK"
          },
          "default" : {
            "content" : {
              "application/problem+json" : {
                "schema" : {
                  "$ref" : "#/components/schemas/ProblemDetail"
                }
              }
            },
            "description" : "A problem detail (RFC 9457)"
          }
        },
        "tags" : [ "jobs-controller" ]
      },
      "post" : {
        "operationId" : "startWorkflow",
        "parameters" : [ {
          "in" : "path",
          "name" : "name",
          "required" : true,
          "schema" : {
            "type" : "string"
          }
        } ],
        "requestBody" : {
          "content" : {
            "application/json" : {
              "schema" : {
                "$ref" : "#/components/schemas/NewRun"
              }
            }
          },
          "required" : true
        },
        "responses" : {
          "202" : {
            "content" : {
              "application/json" : {
                "schema" : {
                  "$ref" : "#/components/schemas/WorkflowRun"
                }
              }
            },
            "description" : "Accepted"
          },
          "default" : {
            "content" : {
              "application/problem+json" : {
                "schema" : {
                  "$ref" : "#/components/schemas/ProblemDetail"
                }
              }
            },
            "description" : "A problem detail (RFC 9457)"
          }
        },
        "tags" : [ "jobs-controller" ]
      }
    }
  }
}
```

</details>

## Regenerating it

§1 to §3 and §5 come from `main`. To bring them up to date, compile windrunner's modules and run [this script](#the-script) with the checkout as its argument. It prints §1:

```sh
mvn -o compile -Dfrontend.skip=true -pl windrunner/workloads,windrunner/lambda-fanout,windrunner/jobs,windrunner/batch-jobs,windrunner/events,windrunner/security,windrunner/integration/integration-api,windrunner/integration/integration-impl,windrunner/web,windrunner/jobs-web,windrunner/test-support,windrunner/architecture-enforcer -am
./api.sh .
```

§2, §3 and §5 are copies of `JobsApi.java`, `IntegrationsApi.java`, the migrations under `batch-jobs` and `integration-impl`, and `jobs-ui/src/shared/api/openapi.json`. §4 is by hand.

### The script

<details>
<summary>api.sh</summary>

```bash
#!/bin/bash
# Prints the public Java API of each published windrunner module, from its compiled classes and its sources.
set -euo pipefail
root=$1
for m in workloads lambda-fanout jobs batch-jobs events security integration/integration-api integration/integration-impl web jobs-web test-support architecture-enforcer; do
  dir=$root/windrunner/$m/target/classes
  src=$root/windrunner/$m/src/main/java
  echo "### \`${m##*/}\`"
  echo
  echo '```java'
  classes=$(cd "$dir" && find . -name '*.class' ! -name 'package-info.class' ! -name '*$[0-9]*' | sed 's|^\./||; s|\.class$||; s|/|.|g' | sort)
  for c in $classes; do
    out=$(javap -protected -cp "$dir" "$c" 2>/dev/null | grep -v '^Compiled from' \
      | grep -vE ' (public final )?(boolean equals\(java.lang.Object\)|int hashCode\(\)|java.lang.String toString\(\));$' \
      | grep -vE 'public static .*\[\] values\(\);|public static .* valueOf\(java.lang.String\);' || true)
    case "$(printf '%s\n' "$out" | head -1)" in
      public*) printf '%s\n\n' "$out" | sed -E 's/java\.(lang|util|time|util\.function)\.([A-Z])/\2/g; s/sh\.ultima\.windrunner\.//g; s/\$/./g' ;;
    esac
  done
  echo '```'
  echo
  # Records as declared: component names, and which may be null.
  records=$(grep -rlE '^public (final )?record ' "$src" 2>/dev/null | sort || true)
  if [ -n "$records" ]; then
    echo "Its records as declared, with their components' names and \`@Nullable\`:"
    echo
    echo '```java'
    for f in $records; do
      awk '/^public (final )?record /{p=1} p{print} p&&/\{/{exit}' "$f" | sed -E 's/ \{ *$/ {}/; s/\{\}\}$/{}/'
    done
    echo '```'
    echo
  fi
done
```

</details>

# Service collection

```csharp
collection.AddPlatformBackgroundTasks(backgroundTaskBuilder => backgroundTaskBuilder
    .ConfigurePersistence(persistenceConfiguration)
    .ConfigureScheduling(schedulingConfiguration)
    .ConfigureExecution(executionConfiguration)
    .AddBackgroundTask(task => task
        .WithMetadata<TestBackgroundTaskMetadata>()
        .WithResult<TestBackgroundTaskResult>()
        .WithError<EmptyError>()
        .HandleBy<TestBackgroundTask>()));
```

# Schema

## Persistence configuration

```json
{
  "SchemaName": string
}
```

- SchemaName \
  Name of a PostgreSQL schema to store background task data

### Example configuration

```json
"Persistence": {
  "SchemaName": "background_tasks"
},
```

## Scheduling configuration

This configuration section used to configure Hangfire scheduler, these parameters are passed directly to Hangfire.

```json
{
  "BatchSize": int,
  "PollingDelay": timespan,
  "CancellationCheckInterval": timespan,
  "SchedulerRetryCount": int,
  "SchedulerRetryDelays": [int]
}
```

- BatchSize \
  Number of tasks fetched per enqueuing run
- PollingDelay \
  Delay between enqueuing runs
- CancellationCheckInterval \
  Delay between cancellation checks
- SchedulerRetryCount \
  Count of retries that hangfire will do, before marking task failed
- SchedulerRetryDelays \
  Delay between hangfire retries, index corresponds to retry number

### Example configuration

```json
"Scheduling": {
  "BatchSize": 10,
  "PollingDelay": "00:00:05",
  "SchedulerRetryCount": 10,
  "SchedulerWorkerCount": 2
}
```


## Execution configuration

```json
{
  "MaxRetryCount": int
}
```

- MaxRetryCount \
  Count of enqueueing retries for before task is moved into failed state

### Example configuration

```json
"Execution": {
  "MaxRetryCount": 5
}
```
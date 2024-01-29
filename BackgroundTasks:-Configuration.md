# Service collection

```csharp
collection.AddPlatformBackgroundTasks(backgroundTaskBuilder => backgroundTaskBuilder
    .ConfigurePersistence(builder.Configuration.GetSection("Infrastructure:BackgroundTasks:Persistence"))
    .ConfigureScheduling(builder.Configuration.GetSection("Infrastructure:BackgroundTasks:Scheduling"))
    .ConfigureExecution(builder.Configuration.GetSection("Infrastructure:BackgroundTasks:Execution"))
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
"Infrastructure": {
  "BackgroundTasks": {
    "Persistence": {
      "SchemaName": "background_tasks"
    }
  }
}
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
"Infrastructure": {
  "BackgroundTasks": {
    "Scheduling": {
      "BatchSize": 10,
      "PollingDelay": "00:00:05",
      "SchedulerRetryCount": 10,
      "SchedulerWorkerCount": 2
    }
  }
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
"Infrastructure": {
  "BackgroundTasks": {
    "Execution": {
      "MaxRetryCount": 5
    }
  }
}
```
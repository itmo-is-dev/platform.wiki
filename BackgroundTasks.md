# Itmo.Dev.Platform.BackgroundTasks

Configurable library for running application specific background tasks.\
Supports task suspension, execution context persistence.

- [Metadata](#metadata)
- [Execution metadata](#executionmetadata)
- [Results](#results)
- [Errors](#errors)
- [Creating you own task](#creating-your-own-task)
  - [BackgroundTaskExecutionResult helpers](#backgroundtaskexecutionresult-helpers)
    - [Success](#success)
    - [Suspended](#suspended)
    - [Failure](#failure)
    - [Cancellation](#cancellation)
- [Start you background task](#start-your-background-task)
- [Background task suspension](#background-task-suspension)
- [Configuration](#configuration)

## Metadata
Metadata is used as a request for running background tasks. Create type, implementing `IBackgroundTaskMetadata`

## ExecutionMetadata

Execution metadata used for restoring task's execution progress from the point it was suspended.

Suspension can occur when task execution is cancelled due to application shutdown
(when OperationCancelledException or TaskCancelledException is thrown).

In this case, execution metadata is persisted and would be loaded when task execution proceeds (when application is restarted).

You can use mutable model as execution metadata, modifying it as the execution process goes. \
To avoid repeating operation execution (ensuring idempotency) modify execution metadata only when changes are persisted,
ex: transaction is committed and you update page token of some long running operation.

## Results
If your task yields some result at the end of its execution, you can create type, implementing `IBackgroundTaskResult`, 
otherwise, if task yields no result, you should use `EmptyExecutionResult` type

## Errors
If you want to emit custom errors during task execution, you can create type, implementing `IBackgroundTaskError`,
otherwise, if your business logic does not account for custom errors, you should use `EmptyError` type

## Creating your own task

Create type, implementing `IBackgroundTask<,,,>` and specify metadata, execution metadata, result and error as generic arguments

```csharp
public class ExampleBackgroundTask : IBackgroundTask<
    EmptyMetadata,
    EmptyExecutionMetadata,
    EmptyExecutionResult,
    EmptyError>
{
    ...
}
```

And implement `ExecuteAsync` method

```csharp
public Task<BackgroundTaskExecutionResult<EmptyExecutionResult, EmptyError>> ExecuteAsync(
        BackgroundTaskExecutionContext<EmptyMetadata, EmptyExecutionMetadata> executionContext,
        CancellationToken cancellationToken)
```

### BackgroundTaskExecutionResult helpers

Task execution has to finish with one of the certain results (success, suspended, failure, cancellation)\
To return there values, use special static helper class - `BackgroundTaskExecutionResult`\
It provides builders for the results. These builders has two kinds of methods `With*` and `For*`. 
The difference between them, is that `With*` methods used for parameters, that expect values, and `For*` methods, used 
to specify type arguments (for type inference).\ 
These method's semantics are explained for each result builder in the following section.

#### Success

```csharp
BackgroundTaskExecutionResult.Success.WithResult(EmptyExecutionResult.Value).ForError<EmptyError>();
```

As success result expects a result object, method `WithResult` is used to specify result part of task execution result.\
As success result does not expect error, method `ForError` is used to specify error type, without returning any error.

Alternatively, if you have empty result, or empty error, you can use methods `WithEmptyResult` and `ForEmptyError` respectively.

#### Suspended

```csharp
BackgroundTaskExecutionResult.Suspended.ForResult<EmptyExecutionResult>().ForError<EmptyError>();
```

As suspended result does not expect a result object, method `ForResult` is used to specify result type, without returning any value.\
As suspended result does not expect error, method `ForError` is used to specify error type, without returning any error.

Alternatively, if you have empty result, or empty error, you can use methods `ForEmptyResult` and `ForEmptyError` respectively.

#### Failure

```csharp
BackgroundTaskExecutionResult.Failure.ForResult<EmptyExecutionResult>().WithError(EmptyError.Value);
```

As failure result does not expect a result object, method `ForResult` is used to specify result type, without returning any value.\
As failure result expects a possible error, method `WithError` is used to specify error part of task execution result.

Alternatively, if you have empty result, or empty error, you can use methods `ForEmptyResult` and `WithEmptyError` respectively.

#### Cancellation

```csharp
BackgroundTaskExecutionResult.Cancellation.ForResult<EmptyExecutionResult>().WithError(EmptyError.Value);
```

As cancellation result does not expect a result object, method `ForResult` is used to specify result type, without returning any value.\
As cancellation result expects a possible error, method `WithError` is used to specify error part of task execution result.

Alternatively, if you have empty result, or empty error, you can use methods `ForEmptyResult` and `WithEmptyError` respectively.

## Start your background task

Use `IBackgroundTaskRunner` type and it's `StartBackgroundTask` builder property to run your background task.\
You have to specify metadata, execution metadata and handler of type `IBackgroundTask<,,,>` configured 
with specified metadata and execution metadata types.

```csharp
await _runner
    .StartBackgroundTask
    .WithMetadata(EmptyMetadata.Value)
    .WithExecutionMetadata(EmptyExecutionMetadata.Value)
    .RunWithAsync<SampleBackgroundTask>(default);
```

`RunAsync` method will return `BackgroundTaskId` object, you can store it to work with started task in the future.

## Background task suspension

You can suspend background task execution and proceed it later (ex: waiting for kafka callback, or user interaction through UI)

To suspend task, return suspended result from it's execution, after the task proceeding would be invoked, task will restart. 
You should store some task state in execution metadata, as it will be saved after task in suspended, and task will be executed 
with this metadata when it is proceeded.

```csharp
public async Task<BackgroundTaskExecutionResult<EmptyExecutionResult, EmptyError>> ExecuteAsync(
        BackgroundTaskExecutionContext<EmptyMetadata, EmptyExecutionMetadata> executionContext,
        CancellationToken cancellationToken)
{
    ...
    
    if (...)
    {
        ...

        return BackgroundTaskExecutionResult.Suspended.ForEmptyResult().ForEmptyError();   
    }
    
    ...
}
```

To proceed task execution, use `IBackgroundTaskRunner`'s `ProceedBackgroundTask` builder property.\
You have to configure builder with task search method (either with Id or BackgroundTaskQuery), and optionally, 
you can configure some execution metadata modification (for example, to pass some data from kafka callback or request directly to background task)

```csharp
await _runner
    .ProceedBackgroundTask
    .WithId(backgroundTaskId)
    .WithoutExecutionMetadataModification()
    .ProceedAsync(default);
```

`ProceedAsync` method will return `ProceedTaskResult` object, which can be one of success, task not found, 
multiple tasks found, invalid task (background task is configured to use different `IBackgroundTask<,,,>` handler), 
execution metadata modification failure (execution metadata of task is configured to use different type of `IBackgroundTaskExecutionMetadata`) 

## Configuration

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

### Schema

#### Persistence configuration

```json
{
  "SchemaName": string
}
```

- SchemaName \
  Name of a PostgreSQL schema to store background task data

#### Scheduling configuration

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


#### Execution configuration

```json
{
  "MaxRetryCount": int
}
```

- MaxRetryCount \
  Count of enqueueing retries for before task is moved into failed state
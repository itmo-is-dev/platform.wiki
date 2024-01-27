Complex, multi-state tasks easily become a giant code-mess class.
A good way to overcome this, is to decompose each execution steps to its own state. This wiki section describes core concepts and implementation details of using State pattern with Itmo.Dev.Platform.BackgroundTasks.

[sample code](https://github.com/itmo-is-dev/platform/tree/master/samples/Itmo.Dev.Platform.BackgroundTasks.Samples/StateTask)

# Idea

Main pattern implementation idea is described by couple of entities: task state, state handler.

## Entities

Task state denotes a step in task execution it's object must be stored it task's execution metadata, to persist state changes between steps execution. Task state must store the data, required to execute the step. If one step is passing data to another, it has to be done through states.

State handlers are used to implement task execution steps. They receive handled state itself, and some context (usually task id and metadata). As states are stored inside execution metadata, they can be mutable, if you need to persist some step context in event of service being stopped (ex: when loading paginated data, you can store cursor in a state, and update it after each page processing. if application would be stopped, cursor will be restored after application restart).

Moves between the states should be encapsulated in state handlers.

State handler execution can return two kinds of results: Finished, FinishedWithResult. The first one is used to make a state move without returning any task result, so the task would process next state in the same run. Second kind is used to either suspend task execution (in case you need to wait on some operation callback from outside service), or end task execution (with success or failure).

## Waiting states

As state move logic is encapsulated in state handlers, you have to ensure that this abstraction does not leak to outside service code.

Let's imagine that your task state machine is suspended, waiting on some outside callback. This callback is result of some operation, that you started in a previous step, and it has some id. When you receive callback, that this operation is finished, you have to match that operation id with an id of background task you need to proceed.

The naive way to approach this problem is to add a "match table" that will store pairs of operation ids and background task ids. That way, when you receive a callback, you query that table to determine which task you have to proceed.\
Validation is when this approach comes short. In an event of failure, you probably do not want to proceed a task in an invalid state, so you need to check, whether task's state comes after the one that triggers on outside operation and suspends the task. The problem in that case, is that you probably moved your task's state machine to the state that comes after outside operation completion, and you must check the task state against it. This leads to discussed leakage itself, as state sequence encapsulated in state handlers, but you must know it here. 

To solve that problem, you should use waiting states. This is a special kind of state, it does not explicitly denotes a step in your task execution, it is rather used to denote that the task is waiting for some specific outside operation.\
Handler that starts this outside operation, must move state to this waiting state with suspended result. While waiting state handler must perform further state move to the next step of task execution.

When waiting state is added into a task state machine, you should use it to check against when proceeding task.\
Implementation details are presented [further in the article](#waiting-states-1)


# Implementation

## State machine

Define some type to be used as a base class for your states:

```cs
public abstract record TaskState;
```

Define an interface for state handler: 

```cs
public record StateHandlerContext(BackgroundTaskId BackgroundTaskId, StateTaskMetadata Metadata);
```

```cs
public abstract record StateHandlerResult
{
    private StateHandlerResult() { }

    public sealed record Finished(TaskState State) : StateHandlerResult;

    public sealed record FinishedWithResult(
        TaskState State,
        BackgroundTaskExecutionResult<EmptyExecutionResult, StateTaskError> Result) : StateHandlerResult;
}
```

```cs
public interface IStateHandler<in TState> where TState : TaskState
{
    ValueTask<StateHandlerResult> HandleAsync(
        TState state,
        StateHandlerContext context,
        CancellationToken cancellationToken);
}
```

## Waiting states
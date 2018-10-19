The **delegate** building block represents an action that is invoked on service event. The delegate is defined using `DefineDelegate(...)` method:
``` csharp
new HostBuilder()
    .DefineStatefulService(
        serviceBuilder => 
        { 
            serviceBuilder.DefineDelegate(delegateBuilder => { ... });
        })
    .Build()
    .Run()
```

## Setting event to react on

There are multiple events available when configuring delegate for stateful service:

``` csharp
[Flags]
public enum StatefulServiceLifecycleEvent
{
    // This service event occurs when replica initialization begins. 
    //
    // All delegates are guaranteed to be executed before any of ICommunicationListeners is created.
    //
    // **WARNING**: All delegate does **not** have **write** access to reliable state.
    OnStartup,

    // This service event occurs when replica is changing roles.
    //
    // **WARNING**: All delegate does **not** have **write** access to reliable state.
    OnChangeRole,

    // This service event occurs when primary replica begins execution.
    //
    // All delegates are guaranteed to be executed after all ICommunicationListeners are opened. 
    // All delegates have **write** access to reliable state.
    //
    // **WARNING**: This event occurs every time replica is promoted to primary replica.
    OnRun,

    // This service event occurs when replica is shutting down.
    //
    // All delegates are guaranteed to be executed after all ICommunicationListeners are closed.
    //
    // **WARNING**: All delegate does **not** have **write** access to reliable state.
    //
    // **WARNING**: If event payload has IsAborting set to true then replica is terminated
    //              abnormaly and there no more guarantees.
    OnShutdown,

    // This service event occurs when replica detected data loss.
    //
    // Please see the official documentation: 
    // https://docs.microsoft.com/en-us/azure/service-fabric/service-fabric-reliable-services-backup-restore#restore
    OnDataLoss,

    // This service event occurs when replica state is restored.
    //
    // Please see the official documentation:
    // https://docs.microsoft.com/en-us/dotnet/api/microsoft.servicefabric.services.runtime.statefulservicebase.onrestorecompletedasync?view=azure-dotnet
    OnRestoreCompleted
}
```

... or stateless services:

``` csharp
[Flags]
public enum StatelessServiceLifecycleEvent
{
    // This service event occurs when instance initialization begins. 
    //
    // All delegates are guaranteed to be executed before any of ICommunicationListeners is created.
    OnStartup,

    // This service event occurs when instance begins execution.
    //
    // All delegates are guaranteed to be executed after all ICommunicationListeners are opened. 
    OnRun,

    // This service event occurs when instance is shutting down.
    //
    // All delegates are guaranteed to be executed after all ICommunicationListeners are closed.
    //
    // **WARNING**: If event payload has IsAborting set to true then instance is terminated
    //              abnormally and there no more guarantees.
    OnShutdown
}
```

The event to react on is configured using `UseEvent(...)` method. The default event is `StatefulServiceLifecycleEvent.OnRun` when configuring stateful service and `StatelessServiceLifecycleEvent.OnRun` when configuring stateless service. These events are triggered inside the `RunAsync` methods of [StatefulService.RunAsync](https://docs.microsoft.com/en-us/dotnet/api/microsoft.servicefabric.services.runtime.statefulservicebase.runasync?view=azure-dotnet#Microsoft_ServiceFabric_Services_Runtime_StatefulServiceBase_RunAsync_System_Threading_CancellationToken_) / [StatelessService.RunAsync](https://docs.microsoft.com/en-us/dotnet/api/microsoft.servicefabric.services.runtime.statelessservice.runasync?view=azure-dotnet#Microsoft_ServiceFabric_Services_Runtime_StatelessService_RunAsync_System_Threading_CancellationToken_).

> **Information**
>
> _The background jobs are configured as a reaction on `StatefulServiceLifecycleEvent.OnRun` or `StatelessServiceLifecycleEvent.OnRun` events_.

``` csharp
...

.DefineDelegate(
    delegateBuilder => 
    {
        delegateBuilder.UseEvent(/* event */);
    })

...
``` 

You also can configure multiple delegates to react on the same event:

``` csharp
...

.DefineDelegate(
    delegateBuilder => 
    {
        delegateBuilder.UseEvent(StatefulServiceLifecycleEvent.OnRun);
    })
.DefineDelegate(
    delegateBuilder => 
    {
        delegateBuilder.UseEvent(StatefulServiceLifecycleEvent.OnRun);
    })

...
``` 

... or you can configure the same delegate to react on multiple events:

``` csharp
...

.DefineDelegate(
    delegateBuilder => 
    {
        delegateBuilder.UseEvent(
            StatefulServiceLifecycleEvent.OnRun | StatefulServiceLifecycleEvent.OnShutdown);
    })

...
``` 

The detailed information about event can be obtained using invocation context. The type of the invocation context depends on the service type: it is `IStatefulServiceDelegateInvocationContext` for stateful service and `IStatelessServiceDelegateInvocationContext` for stateless service.

Invocation context has the information about the event and in some cases it can include additional payload about the event.

### Additional event payloads (Stateful Service)

#### OnChangeRole

_Context_

``` csharp
public interface IStatefulServiceDelegateInvocationContextOnChangeRole
{
    IStatefulServiceEventPayloadOnChangeRole Payload { get; }
}
```

_Payload_

``` csharp
public interface IStatefulServiceEventPayloadOnChangeRole
{
    ReplicaRole NewRole { get; }
}
```

#### OnShutdown

_Context_

``` csharp
public interface IStatefulServiceDelegateInvocationContextOnShutdown
{
    IStatefulServiceEventPayloadOnShutdown Payload { get; }
}
```

_Payload_

``` csharp
public interface IStatefulServiceEventPayloadOnShutdown
{
    // **true** indicates abnormal termination.
    bool IsAborting { get; }
}
```

#### OnDataLoss

_Context_

``` csharp
public interface IStatefulServiceDelegateInvocationContextOnDataLoss
{
    IStatefulServiceEventPayloadOnDataLoss Payload { get; }
}
```

_Payload_

``` csharp
public interface IStatefulServiceEventPayloadOnDataLoss
{
    IStatefulServiceRestoreContext RestoreContext { get; }
}

// Allows to perform replica state restore from the backup. 
// 
// Please see the official documentation for more explanation:
// https://docs.microsoft.com/en-us/azure/service-fabric/service-fabric-reliable-services-backup-restore
public interface IStatefulServiceRestoreContext
{
    Task RestoreAsync(
        RestoreDescription restoreDescription);

    Task RestoreAsync(
        RestoreDescription restoreDescription,
        CancellationToken cancellationToken);
}
```

> **Warning**
>
> _If `RestoreAsync` completed successfully then underlying service will automatically report successful state restoration._

### Additional event payloads (Stateless Service)

#### OnShutdown

_Context_

``` csharp
public interface IStatelessServiceDelegateInvocationContextOnShutdown
{
    IStatelessServiceEventPayloadOnShutdown Payload { get; }
}
```

_Payload_

``` csharp
public interface IStatelessServiceEventPayloadOnShutdown
{
    // **true** indicates abnormal termination.
    bool IsAborting { get; }
}
```

## Setting action to execute

The action executed on the event is configured using `UseDelegate(...)` method:

``` csharp
...

.DefineDelegate(
    delegateBuilder => 
    {
        delegateBuilder.UseDelegate(() => { ... }));
    })

...
``` 

This method can accept both synchronous i.e. `Action<...>` and asynchronous `Func<..., Task>` actions with up to fifteen parameters. 

> **Information**
>
> _All actions whose return type is different from `Task` or `Task<>` are considered synchronous and their return values are **ignored**._

Action parameters are automatically populated using [dependency injection](https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/Understanding-Dependency-Injection):

``` csharp
...

.DefineDelegate(
    delegateBuilder => 
    {
        delegateBuilder.UseDelegate(
            (ServiceContext context, ICustomService service) => { ... })
    })

...
```

Asynchronous actions can require caller's `CancellationToken`. The `CancellationToken` can be obtained by adding additional `CancellationToken` to action's parameter list.

``` csharp
...

.DefineDelegate(
    delegateBuilder =>
    {
        delegateBuilder.UseDelegate(
            (CancellationToken cancellationToken) => Task.Delay(Timeout.Infinite, cancellationToken));
    }
)

...
```

In addition to `CancellationToken`, `UseDelegate(...)` supports direct injection of the event payload.

> **Warning**
>
> _If delegate is configured to execute on multiple service event then direct payload injection will result in dependency injection error (because each payload is available only in scope of specific service event)_

``` csharp
...

.DefineDelegate(
    delegateBuilder =>
    {
        delegateBuilder.UseDelegate(
            (IStatelessServiceEventPayloadOnShutdown eventPayload) => { ... }));
    }
)

...
```
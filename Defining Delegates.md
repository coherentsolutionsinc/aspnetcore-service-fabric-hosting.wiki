Delegate (or **delegate** building block) represents an action that is invoked on service event. The delegate is defined using `DefineDelegate(...)` method. This method accepts configuration action where all delegate configuration is done.

``` csharp
// Example: Defining a delegate.

new HostBuilder()
    .DefineStatefulService(
        serviceBuilder => 
        { 
            serviceBuilder.DefineDelegate(delegateBuilder => { ... });
        })
    .Build()
    .Run()
```

Delegate configuration is done using `delegateBuilder`. This builder has predefined set of defaults and allows to override and configure all the aspects of delegate execution.

## UseEvent()

Configures a service event when delegate is invoked (default: `StatefulServiceLifecycleEvent.OnRun` for **stateful service** and `StatelessServiceLifecycleEvent.OnRun` for **stateless service**).

``` csharp
// Example: Configuring delegate's service event.

...

.DefineDelegate(
    delegateBuilder => 
    {
        delegateBuilder.UseEvent(/* event */);
    })

...
``` 

Different service types has different service events. The values accepted by `UseEvent(...)` depends on the type of service being configured.

When configuring **stateful service** the `UseEvent(...)` accepts values of `StatefulServiceLifecycleEvent` enumeration.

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

When configuring **stateless service** the `UseEvent(...)` accepts values of `StatelessServiceLifecycleEvent` enumeration.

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

Every delegate can be configured to run on multiple service events.

``` csharp
// Example: Configuring a delegate to run on multiple service events: OnRun and OnShutdown.

...

.DefineDelegate(
    delegateBuilder => 
    {
        delegateBuilder.UseEvent(
            StatefulServiceLifecycleEvent.OnRun | StatefulServiceLifecycleEvent.OnShutdown);
    })

...
``` 

Detailed information about service event can be obtained using invocation context. The type of the invocation context depends on the service type: it is `IStatefulServiceDelegateInvocationContext` for **stateful service** and `IStatelessServiceDelegateInvocationContext` for **stateless service**.

In addition to information provided by invocation context each service event itself can has a payload.

### Events with payload (Stateful Service)

* OnChangeRole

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

* OnShutdown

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

* OnDataLoss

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
    //
    // **WARNING**: If RestoreAsync completed successfully then underlying service will automatically
    //              report successful state restoration.
    public interface IStatefulServiceRestoreContext
    {
        Task RestoreAsync(
            RestoreDescription restoreDescription);

        Task RestoreAsync(
            RestoreDescription restoreDescription,
            CancellationToken cancellationToken);
    }
    ```

### Events with payload (Stateless Service)

* OnShutdown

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

## UseDelegate(...)

Configures a delegate to be executed on the service event (default: **none**)

``` csharp
// Example: Configuring a parameterless delegate to executed on default service event.

...

.DefineDelegate(
    delegateBuilder => 
    {
        delegateBuilder.UseDelegate(() => { ... }));
    })

...
``` 

`UseDelegate(...)` can accept both synchronous i.e. `Action<...>` and asynchronous `Func<..., Task>` delegates (**async / await** usage is **allowed**) with up to fifteen parameters. All delegates whose return type is different from `Task` or `Task<>` are considered synchronous and their return values are ignored. 

All delegate parameters are automatically populated using [dependency injection](https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/Understanding-Dependency-Injection). 

``` csharp
// Example: Configuring delegate with parameters 
//          to be resolved using dependency injection.

...

.DefineDelegate(
    delegateBuilder => 
    {
        delegateBuilder.UseDelegate(
            (ServiceContext context, ICustomService service) => { ... })
    })

...
```

Asynchronous delegates can require caller's `CancellationToken`. The `CancellationToken` can be obtained by adding `CancellationToken` parameter to delegate.

``` csharp
// Example: Obtaining CancellationToken in asynchronous delegate.
//
// **WARNING**: Payload injection is safe to use only when delegate
//              is configured to  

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

``` csharp
// Example: Obtaining event payload as delegate parameter.
//
// **WARNING**: If delegate is configured to execute on multiple service event then
//              direct payload injection will result in dependency injection error 
//              (because each payload is available only in scope of specific service event)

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
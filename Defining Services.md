The stateful service is defined using `DefineStatefulService(...)` method:

``` csharp
new HostBuilder()
    .DefineStatefulService(serviceBuilder => { ... })
    .Build()
    .Run()
```

The stateless service is defined using `DefineStatelessService(...)` method:


``` csharp
new HostBuilder()
    .DefineStatelessService(serviceBuilder => { ... })
    .Build()
    .Run()
```

You can define more than one service using the same `HostBuilder` instance. This is done using multiple calls to `DefineStatefulService(...)` and `DefineStatelessService(...)` methods:

``` csharp
new HostBuilder()
    .DefineStatefulService(serviceBuilder => { ... })
    .DefineStatelessService(serviceBuilder => { ... })
    .Build()
    .Run()
```

> **Warning**
>
> _When configuring multiple services within the same assembly and these services use shared process hosting model then all statics are shared between services. More information about shared hosting process model can be found https://docs.microsoft.com/en-us/azure/service-fabric/service-fabric-hosting-model_

## Linking service configuration to service declaration

No matter whether you are defining stateful or stateless service the service configuration **has to be** linked to the one of the service types declared in `ServiceManifest.xml`. 

``` xml
<ServiceManifest Name="ServicePkg" Version="1.0.0">
    <ServiceTypes>
        <!-- @ServiceTypeName is the service type name. -->
        <StatefulServiceType 
            ServiceTypeName="StatefulServiceType" 
            HasPersistedState="true" />
    </ServiceTypes>
</ServiceManifest>
```

The linkage is done using `UseServiceType(...)` method:

``` csharp
...

.DefineStatefulService(
    serviceBuilder => 
    {
        // The value matches the @ServiceTypeName in ServiceManifest.xml
        serviceBuilder.UseServiceType("StatefulServiceType");
    })

...
```

## Reconfiguring service's Event Source

ETW (Event Tracing for Windows) is the recommended way to report service events in Service Fabric. By default on startup infrastructure creates an instance self-descriptive event source with `AppType-ServiceType` name. This event source doesn't define any identifiable events and used to replicate events written using `ILogger<T>` interface (please see [Understanding Logging](https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/Understanding-Logging)).

The default behavior can be overridden using `SetupEventSource(...)` method:

``` csharp
.DefineStatefulService(
    serviceBuilder =>
    {
        serviceBuilder
            .SetupEventSource(eventSourceBuilder => { ... });
    })
```

The re-configuration is done by overriding the implementation of the event source. This is done using `UseImplementation(...)` method:

``` csharp
.DefineStatefulService(
    serviceBuilder =>
    {
        serviceBuilder
            .SetupEventSource(
                eventSourceBuilder =>
                {
                    eventSourceBuilder
                        .UseImplementation(() => ServiceEventSource.Current);
                })
    })
```

The `UseImplementation(...)` method allows to specify a factory function used to create an instance of event source. 

> **Information**
>
> _The event source `class` should implement `IServiceEventSource` interface. This is required to support `ILogger<T>` event redirection._

Here is the example of event source `class` implementation:

``` csharp
[EventSource(Name = "App-Service")]
internal sealed class ServiceEventSource 
    : EventSource, IServiceEventSource
{
    public static class Keywords
    {
        public const EventKeywords ApiController 
            = (EventKeywords) 0x4L;
    }

    private const int ServiceMessageEventId = 2;

    private const int GetValueMethodInvokedId = 7;

    public static readonly ServiceEventSource Current 
        = new ServiceEventSource();

    [Event(GetValueMethodInvokedId, 
        Level = EventLevel.Informational, 
        Message = "GetValueMethodInvoked", 
        Keywords = Keywords.ApiController)]
    public void GetValueMethodInvoked()
    {
        this.WriteEvent(GetValueMethodInvokedId);
    }

    public void WriteEvent<T>(
        ref T eventData)
        where T : ServiceEventSourceData
    {
        this.ServiceMessage(
            eventData.ServiceName,
            eventData.ServiceTypeName,
            eventData.ReplicaOrInstanceId,
            eventData.PartitionId,
            eventData.ApplicationName,
            eventData.ApplicationTypeName,
            eventData.NodeName,
            eventData.EventMessage);
    }

    [Event(ServiceMessageEventId, 
        Level = EventLevel.Informational, 
        Message = "{7}")]
    private void ServiceMessage(
        string serviceName,
        string serviceTypeName,
        long replicaOrInstanceId,
        Guid partitionId,
        string applicationName,
        string applicationTypeName,
        string nodeName,
        string message)
    {
        this.WriteEvent(
            ServiceMessageEventId,
            serviceName,
            serviceTypeName,
            replicaOrInstanceId,
            partitionId,
            applicationName,
            applicationTypeName,
            nodeName,
            message);
    }
}
```

This implementation has two events defined: `ServiceMessage` and `GetValueMethodInvoked`:

* The `ServiceMessage` event is used to write all entries redirected from `ILogger<T>`.
* The `GetValueMethodInvoked` method is intended to be used directly in code: `ServiceEventSource.Current.GetValueMethodInvoked(...)`.

### Specialized Interfaces

Writing events through `ILogger<T>` doesn't allow you to leverage all the benefits of the event source and usage of the singleton instance hardly can be called "best practice". 

The infrastructure provides a support for so called **specialized interfaces**. These interfaces are derived from `IServiceEventSourceInterface`.

``` csharp
public interface IApiServiceEventSource : IServiceEventSourceInterface
{
    void GetValueMethodInvoked();
}
```

When event source `class` implements a specialized interface then during initialization the same instance of event source is automatically registered in all dependency injection containers as interfaces, type and as `IServiceEventSource` interface. 

``` csharp
[EventSource(Name = "App-Service")]
internal sealed class ServiceEventSource 
    : EventSource, 
      IServiceEventSource, 
      IServiceEventSourceInterface
{
    ...
}
```

Usage of specialized interfaces allows to hide the implementation behind the specifically designed interface and leverage benefits of interface segregation, usage of event sourcing, etc.

## Defining Delegates

The delegate is defined using `DefineDelegate(...)` method:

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

### Configuring delegate event

The delegates are executed as reaction on service life-cycle events. The stateful and stateless services define a rich set of events:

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

The event to react on is configured using `UseEvent(...)` method:

``` csharp
...

.DefineDelegate(
    delegateBuilder => 
    {
        delegateBuilder.UseEvent(/* event */);
    })

...
``` 

By default the delegate is configured to react on `StatefulServiceLifecycleEvent.OnRun` when configuring stateful service and `StatelessServiceLifecycleEvent.OnRun` when configuring stateless service. 

> **Information**
>
> _The background jobs are configured as a reaction on `StatefulServiceLifecycleEvent.OnRun` and `StatelessServiceLifecycleEvent.OnRun` events_.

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

Detailed information about the event can be obtained from invocation context. The type of the invocation context depends on the service type: it is `IStatefulServiceDelegateInvocationContext` for stateful service and `IStatelessServiceDelegateInvocationContext` for stateless service.

Invocation context has the information about the event and in some cases it can include additional payload about the event.

#### Stateful Service event invocation contexts and payloads

##### OnChangeRole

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

##### OnShutdown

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

##### OnDataLoss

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

#### Stateless Service event invocation contexts and payloads

##### OnShutdown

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

## Configuring action to execute

The action to execute is configured using `UseDelegate(...)` method:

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
> _All actions whose return type is different from `Task` or `Task<>` are considered synchronous and their return values are **ignored**. All Action parameters are automatically populated using [dependency injection](https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/Understanding-Dependency-Injection)_

Asynchronous actions can require caller's `CancellationToken`. The `CancellationToken` can be obtained by adding additional `CancellationToken` to action's parameter list:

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
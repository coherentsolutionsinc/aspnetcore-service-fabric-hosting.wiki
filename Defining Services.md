The **service** building block represents a configuration of [reliable service](https://docs.microsoft.com/en-us/azure/service-fabric/service-fabric-reliable-services-introduction). The service configuration is started using `DefineStatefulService(...)`:

``` csharp
new HostBuilder()
    .DefineStatefulService(serviceBuilder => { ... })
    .Build()
    .Run()
```

... or `DefineStatelessService(...)` extension method on existing `HostBuilder` instance:


``` csharp
new HostBuilder()
    .DefineStatelessService(serviceBuilder => { ... })
    .Build()
    .Run()
```

## Linking service configuration to service declaration

Service configuration **has to be** linked to the one of the service types declared in `ServiceManifest.xml`. This is done by calling `UseServiceType(...)` method.

``` xml
<ServiceManifest Name="ServicePkg" Version="1.0.0">
    <ServiceTypes>
        <!-- @ServiceTypeName is the service type name. -->
        <StatefulServiceType ServiceTypeName="StatefulServiceType" HasPersistedState="true" />
    </ServiceTypes>
</ServiceManifest>
```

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

You also can configure more than one service. This is done using configuration in `ServiceManifest.xml` and by multiple calls to `DefineStatefulService(...)` or `DefineStatelessService(...)` methods.

``` xml
<ServiceManifest Name="ServicePkg" Version="1.0.0">
    <ServiceTypes>
        <StatefulServiceType ... />
        <StatelessServiceType ... />
    </ServiceTypes>
</ServiceManifest>
```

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

## Reconfiguring service's Event Source

Because of dynamic nature of the Service Fabric environment ETW (Event Tracing for Windows) is the recommended way to report service events. By default on startup service creates an instance self-descriptive event source with **AppType-ServiceType** name. This event source doesn't define any identifiable events and used to replicate events written using `ILogger<T>` implementation (please see [Understanding Logging](https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/Understanding-Logging)).

Service supports a way to override the instance of event source to use. This is done using `SetupEventSource(...)` method.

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

The `UseImplementation(...)` method allows to specify a factory function used to create an instance of event source. The event source `class` should implement `IServiceEventSource` interface - this is required to support `ILogger<T>` event redirection. 

_One of the `UseImplementation(...)` factory function can use dependency injection support when creating instance of event source. The event source has access to [event source](https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/Understanding-Dependency-Injection#Event-Source) level dependencies. 

The typical event source `class` can look like this:

``` csharp
[EventSource(Name = "App-Service")]
internal sealed class ServiceEventSource : EventSource, IServiceEventSource
{
    public static class Keywords
    {
        public const EventKeywords ApiController = (EventKeywords) 0x4L;
    }

    private const int ServiceMessageEventId = 2;

    private const int GetValueMethodInvokedId = 7;

    public static readonly ServiceEventSource Current = new ServiceEventSource();

    [Event(GetValueMethodInvokedId, Level = EventLevel.Informational, Message = "GetValueMethodInvoked", Keywords = Keywords.ApiController)]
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

    [Event(ServiceMessageEventId, Level = EventLevel.Informational, Message = "{7}")]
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

This implementation has two events defined `ServiceMessage` and `GetValueMethodInvoked`. The `ServiceMessage` event is used to write all logs redirected from `ILogger<T>` usage through the `WriteEvent` method. The `GetValueMethodInvoked` method can be consumed directly in code by using the singleton instance `ServiceEventSource.Current.GetValueMethodInvoked(...)`.

### Specialized Interfaces

Because writing events through `ILogger<T>` doesn't allow us to leverage all the benefits of the event source and usage of singleton instance hardly can be called "best practice" the infrastructure provides a support for so called **specialized interfaces**. These interfaces are derived from `IServiceEventSourceInterface` and are implemented by event source `class`.

``` csharp
public interface IApiServiceEventSource : IServiceEventSourceInterface
{
    void GetValueMethodInvoked();
}
```

``` csharp
[EventSource(Name = "App-Service")]
internal sealed class ServiceEventSource : EventSource, IServiceEventSource, IServiceEventSourceInterface
{
    ...
}
```

During initialization the same instance of event source is automatically registered in all dependency injection containers using these interfaces, its type and by `IServiceEventSource` interface. This allows to hide the implementation behind the specifically designed interface and leverage benefits of interface segregation, usage of event sourcing, etc.

## What's next?

Service configuration is composed from multiple components: [event source](https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/Configuring-Services#Reconfiguring-service-s-Event-Source), [event handlers, background jobs](https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/Configuring-Event-Handlers-and-Background-Jobs) and [endpoints](https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/Configuring-Endpoints).

All these components implement the real service workload.
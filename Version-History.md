## Version 1.5.2

### Announcement

* Introduced multi-targeting (.NET Standard / .NET Core 3.1)
* Updated all Service Fabric references to 4.0.477

## Version 1.5.1

### Announcement

* Updated all Service Fabric references to 4.0.457.

### New

* Introduced new **local runtime** mode. This mode allows debugging **stateless services** which make use of **aspnetcore listeners** locally without a need to deploy service to local cluster.

  _Please see the [documentation](https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/Understanding-Local-Runtime) and [sample](https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/tree/master/samples/using-local-runtime) for more details._

* Support for configuration of additional **delegates** on service events (_service package_).

    ``` csharp
    new HostBuilder()
      .DefineStatefulService(
        serviceBuilder =>
        {
          serviceBuilder
            .DefineDelegate(delegateBuilder => 
              delegateBuilder.UseEvent(
                StatefulServiceLifecycleEvent.OnConfigPackageAdded));
        })
      .Build()
      .Run();
    ```

    _Please see the [documentation](https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/Defining-Delegates) for more details._

* New sample **reacting-on-service-package-events** is now available to demonstrate how service package events are raised during application upgrade.

    _Please see the [sample](https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/tree/master/samples/reacting-on-service-package-events) for more details._

* New sample **using-local-runtime** is now available to demonstrate how **stateless service** can be debugged without deploying it to Service Fabric cluster.

    _Please see the [sample](https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/tree/master/samples/using-local-runtime) for more details._

### Fixed

* Fixed an issue when dependency resolution of non-generic type registered as generic interface was causing `ArgumentException($"<parameter name> isn't a generic parameter.")` exception.

## Version 1.4.0

### New

* Support custom `ICommunicationListener` configuration.

    ``` csharp
    private static void Main(string[] args)
    {
      new HostBuilder()
        .DefineStatefulService(
          serviceBuilder =>
          {
            serviceBuilder
              .DefineGenericListener(...)
                listenerBuilder =>
                {
                  listenerBuilder
                    .UseCommunicationListener(
                      (context, name, provider) =>
                      {
                        return /* ICommunicationListener */;
                      })
                });
          })
        .Build()
        .Run();
    }
    ```

    _Please see the [documentation](https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/Defining-Listeners#configuring-generic-listener) for more details._

## Version 1.3.0

### Announcement

* The project [wiki](https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki) was updated significantly.

### Breaking Changes

* The `IServiceEventSource` interface was completely redesigned:

    ``` csharp
    public interface IServiceEventSource
    {
      void WriteEvent<T>(
        ref T eventData)
        where T : ServiceEventSourceData;
    }
    ```

### New

* Support for service's event source (ETW) configuration.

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

    _Please see the [documentation](https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/Defining-Services#reconfiguring-services-event-source) for more details._

* New sample **configuring-custom-event-source** - this sample demonstrates how to configure custom event source to be used for logging and tracing purposes.

    _Please see the [sample](https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/tree/master/samples/configuring-custom-event-source) for more details._

## Version 1.2.1

### Fixed

* An issue when injection of `IStatefulServiceEventPayloadOnDataLoss` was failing for **delegates** configured to react on `StatefulServiceLifecycleEvent.OnDataLoss` event.

## Version 1.2.0

### New

* Support for configuration of the service event when **delegate** is executed.

    ``` csharp
    new HostBuilder()
      .DefineStatefulService(
        serviceBuilder =>
        {
          serviceBuilder
            .DefineDelegate(delegateBuilder => delegateBuilder.UseEvent(...));
        })
      .DefineStatelessService(
        serviceBuilder => 
        {
          serviceBuilder
            .DefineDelegate(delegateBuilder => delegateBuilder.UseEvent(...));      
        })
      .Build()
      .Run();
    ```

    _Please see the [documentation](https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/Defining-Delegates) for more details._

* New sample **reacting-on-service-lifecycle-events** is now available to try configuring **delegates** to react on service events.

    _Please see the [sample](https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/tree/master/samples/reacting-on-service-lifecycle-events) for more details._

### Fixed

* An issue when events written using `ILogger<T>` from **delegate** body weren't redirected into ETW.

## Version 1.1.0

### Announcements

* This version requires [Microsoft.ServiceFabric.AspNetCore.HttpSys](https://www.nuget.org/packages/Microsoft.ServiceFabric.AspNetCore.HttpSys). This is required in order to avoid conflict on [Microsoft.ServiceFabric.AspNetCore.Abstractions](https://www.nuget.org/packages/Microsoft.ServiceFabric.AspNetCore.Abstractions/) dependency. This is a subject to change in the next release i.e. there would be separate packages for using Kestrel and HttpSys servers. 

    _Please see the [issue](https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/issues/55) for more details._

### Breaking Changes

* Renamed **remoting listener** `UseSerializer<TSerializer>(...)` to `UseSerializationProvider<TSerializationProvider>(...)`
* Renamed **remoting listener** `ServiceHostRemotingCommunicationListenerComponents.MessageDispatcher` to `ServiceHostRemotingCommunicationListenerComponents.MessageHandler` and its type changed from [ServiceRemotingMessageDispatcher](https://docs.microsoft.com/en-us/dotnet/api/microsoft.servicefabric.services.remoting.v2.runtime.serviceremotingmessagedispatcher?view=azure-dotnet) to [IServiceRemotingMessageHandler](https://docs.microsoft.com/en-us/dotnet/api/microsoft.servicefabric.services.remoting.v2.runtime.iserviceremotingmessagehandler?view=azure-dotnet).
* Signature of `UseCommunicationListener(...)` for **aspnetcore listener** has changed:

    From:

    ``` csharp
    public static TCaller UseCommunicationListener<TCaller>(
      this TCaller @this,
      ServiceHostAspNetCoreCommunicationListenerFactory factoryFunc);
      where TCaller 
        : IConfigurableObject<IServiceHostAspNetCoreListenerReplicaTemplateConfigurator>
    ```

    To:

    ``` csharp
    public static TCaller UseCommunicationListener<TCaller>(
      this TCaller @this,
      ServiceHostAspNetCoreCommunicationListenerFactory factoryFunc,
      Action<IWebHostBuilder> configAction);
      where TCaller 
        : IConfigurableObject<IServiceHostAspNetCoreListenerReplicaTemplateConfigurator>
    ```

    The `configAction` is called after all configuration action registered via `ConfigureWebHost(...)` method are executed. 

### New

* Improved support of hierarchy dependency injection. Now all open-generic singletons registered as `interface` type are correctly proxied to lower levels.

    ``` csharp
    new HostBuilder()
      .ConfigureServices(
        services =>
        {
          // All requests to IOpenGeneric<T> with the same T
          // would result into same instance in both 
          // FirstEndpoint and SecondEndpoint.
          services.AddSingleton<IOpenGeneric<>, OpenGeneric<>>();
        })
      .DefineStatefulService(
        serviceBuilder =>
        {
          serviceBuilder
            .DefineAspNetCoreListener(
              listenerBuilder =>
              {
                listenerBuilder.UseEndpoint("FirstEndpoint");
              })
            .DefineAspNetCoreListener(
              listenerBuilder =>
              {
                listenerBuilder.UseEndpoint("SecondEndpoint");
              });
        })
      .Build()
      .Run();
    ```

    _Please see the [documentation](https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/Understanding-Dependency-Injection) for more details._

* Support for [HttpSysCommunicationListener](https://github.com/Microsoft/service-fabric-aspnetcore/blob/develop/src/Microsoft.ServiceFabric.AspNetCore.HttpSys/HttpSysCommunicationListener.cs) when configuring **aspnetcore listener**.

    ``` csharp
    ...

    .DefineAspNetCoreListener(
      listenerBuilder => 
      {
        listenerBuilder.UseHttpSys(); 
      })
    
    ...
    ``` 

    _Please see the [documentation](https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/Defining-Listeners#configuring-aspnet-core-listener) for more details._

* Support for customization of [IServiceRemotingMessageHandler](https://docs.microsoft.com/en-us/dotnet/api/microsoft.servicefabric.services.remoting.v2.runtime.iserviceremotingmessagehandler?view=azure-dotnet) when configuring **remoting listener**. 
    ``` csharp
    ...

    .DefineRemotingListener(
      listenerBuilder => 
      {
        listenerBuilder.UseHandler<THandler>(); 
      })
    
    ...
    ``` 

    _Please see the [documentation](https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/Defining-Listeners#configuring-remoting-listener) for more details._

* Support for manual dependency injection when configuring **remoting listener**.

    _Remoting API Implementation_

    ``` csharp
    ...

    .DefineRemotingListener(
      listenerBuilder => 
      {
        listenerBuilder.UseImplementation<ApiServiceImpl>(
          provider => new ApiServiceImpl());
      })
    
    ...
    ```

    _Remoting Serialization Provider_

    ``` csharp
    ...

    .DefineRemotingListener(
      listenerBuilder => 
      {
        listenerBuilder.UseSerializer<TSerializer>(
          provider => new SerializerImpl());
      })
    
    ...
    ```

    _Remoting Message Handler_

    ``` csharp
    ...

    .DefineRemotingListener(
      listenerBuilder => 
      {
        listenerBuilder.UseHandler<THandler>(
          provider => new HandlerImpl()); 
      })
    
    ...
    ``` 

    _Please see the [documentation](https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/Defining-Listeners#configuring-remoting-listener) for more details._

* Support for customization of server options and transport settings when configuring **aspnetcore listener** or **remoting listener**.

    Configure with [HttpSysOptions](https://docs.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.server.httpsys.httpsysoptions?view=aspnetcore-2.1) when using HttpSys.

    ``` csharp
    ...

    .DefineAspNetCoreListener(
      listenerBuilder => 
      {
        listenerBuilder.UseHttpSys(options => { ... });
      })
    
    ...
    ``` 

    Configure with [KestrelServerOptions](https://docs.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.server.kestrel.kestrelserveroptions?view=aspnetcore-2.0) when using Kestrel.

    ``` csharp
    ...

    .DefineAspNetCoreListener(
      listenerBuilder => 
      {
        listenerBuilder.UseKestrel(options => { ... }); 
      })
    
    ...
    ```

    Configure with [FabricTransportRemotingListenerSettings](https://docs.microsoft.com/en-us/dotnet/api/microsoft.servicefabric.services.remoting.fabrictransport.runtime.fabrictransportremotinglistenersettings?view=azure-dotnet) when using remoting.

    ``` csharp
    ...

    .DefineRemotingListener(
      listenerBuilder => 
      {
        listenerBuilder.UseSettings(() => new FabricTransportRemotingListenerSettings()));
      })
    
    ...
    ``` 

    _Please see the [documentation](https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/Defining-Listeners) for more details._

## Version 1.0.0

### Announcements

* We are released!

### Breaking Changes

* Renamed `.UseEndpointName(...)` to `.UseEndpoint(...)` for both **aspnetcore listener** and **remoting listener**.

## Version 0.9.4-alpha

### Breaking Changes

* Replace `ConfigureStatefulService(...)` and `ConfigureStatelessService(...)` with `DefineStatefulService(...)` and `DefineStatelessService(...)` methods. This is related to the updated behavior of these methods - previously their behavior was additive and used to configure single **stateful service** or **stateless service**. Now each call to `DefineStatefulService(...)` or `DefineStatelessService(...)` would result into registration of new **service**.
 
    _Please see the [documentation](https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/Defining-Services) for more details._

* Removed `ConfigureDependencies(...)` from **aspnetcore listener**  because there is no generic way to override `IServiceCollection` used by `WebHostBuilder`.

### New

* A way to override dependencies container used in **service**, **delegate** and **remoting listener** using `UseDependencies(...)` method.
* A way to define a **delegate** to execute in service `RunAsync(...)` method ([article](https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/Defining-Delegates))

## Version 0.8.2-alpha

### Fixed

* A bug when ServiceType was registered multiple times.
  
    _Please see the [issue](https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/issues/30) for more details._

## Version 0.8.1-alpha

### Announcement

* Integration with [HostBuilder](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/host/generic-host?view=aspnetcore-2.1). This allows easy-to-go configuration flow.
* Project is renamed to **CoherentSolutions.Extensions.Hosting.ServiceFabric**.

## Version 0.7.2-alpha

### New

* Support for Service Remoting V2.

    _Please see the [documentation](https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/Defining-Listeners#configuring-remoting-listener) for more details._

* Support for hierarchical dependency injection when configuring **stateful service** or **stateless service**.

    _Please see the [documentation](https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/Understanding-Dependency-Injection) for more details._

## Version 0.6.3-alpha

### Fixed

* A bug when minimal configuration of `IWebHost` throw an exception.

    _Please see the [issue](https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/issues/6) for more details._

## Version 0.6.2-alpha

### New

* Support for Microsoft.Extensions.Logging event redirection to ETW. 

    _Please see the [documentation](https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/Understanding-Logging) for more details._

## Version 0.5.1-alpha

### Announcement

* The initial release.
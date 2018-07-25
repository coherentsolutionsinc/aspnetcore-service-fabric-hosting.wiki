## Version 1.1 (upcoming)

### Breaking Changes

* Renamed **remoting listener** `UseSerializer<TSerializer>(...)` to `UseSerializationProvider<TSerializationProvider>(...)`
* When overriding communication listener on **remoting listener** by `UseCommunicationListener(...)` the property `ServiceHostRemotingCommunicationListenerComponents.MessageDispatcher` was renamed to `ServiceHostRemotingCommunicationListenerComponents.MessageHandler` and its type changed from [ServiceRemotingMessageDispatcher](https://docs.microsoft.com/en-us/dotnet/api/microsoft.servicefabric.services.remoting.v2.runtime.serviceremotingmessagedispatcher?view=azure-dotnet) to [IServiceRemotingMessageHandler](https://docs.microsoft.com/en-us/dotnet/api/microsoft.servicefabric.services.remoting.v2.runtime.iserviceremotingmessagehandler?view=azure-dotnet).

Renamed **remoting listener** `UseSerializer<TSerializer>(...)` to `UseSerializationProvider<TSerializationProvider>(...)`

### New

* Added additional overloads for customization of remoting implementation and remoting serializer with support manual dependency injection when defining **remoting listener**.

    _Remoting Implementation_

    ``` csharp
    ...

    .DefineRemotingListener(
        listenerBuilder => 
        {
            listenerBuilder.UseImplementation<ApiServiceImpl>(provider => new ApiServiceImpl());
        })
    
    ...
    ```

    _Remoting Serializer_

    ``` csharp
    ...

    .DefineRemotingListener(
        listenerBuilder => 
        {
            listenerBuilder.UseSerializer<TSerializer>(provider => new SerializerImpl());
        })
    
    ...
    ```

    More details is available on [wiki][8].

* Added configuration support for [WebListenerCommunicationListener](https://docs.microsoft.com/en-us/dotnet/api/microsoft.servicefabric.services.communication.aspnetcore.weblistenercommunicationlistener?view=azure-dotnet) including overload to customize [WebListenerOptions](https://docs.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.server.weblistener.weblisteneroptions?view=aspnetcore-1.1) when configuring **aspnetcore listener**.
    ``` csharp
    ...

    .DefineAspNetCoreListener(
        listenerBuilder => 
        {
            listenerBuilder.UseWebListener(); 
            listenerBuilder.UseWebListener(options => { /* configure options */ });
        })
    
    ...
    ``` 

* Support for customization of [IServiceRemotingMessageHandler](https://docs.microsoft.com/en-us/dotnet/api/microsoft.servicefabric.services.remoting.v2.runtime.iserviceremotingmessagehandler?view=azure-dotnet) when defining **remoting listener**. 
    ``` csharp
    ...

    .DefineRemotingListener(
        listenerBuilder => 
        {
            listenerBuilder.UseHandler<THandler>(); 
            listenerBuilder.UseHandler<THandler>(() => new HandlerImpl()); 
            listenerBuilder.UseHandler<THandler>(provider => new HandlerImpl()); 
        })
    
    ...
    ``` 

    More details is available on [wiki][8].

* Support for customization of [FabricTransportRemotingListenerSettings](https://docs.microsoft.com/en-us/dotnet/api/microsoft.servicefabric.services.remoting.fabrictransport.runtime.fabrictransportremotinglistenersettings?view=azure-dotnet) when defining **remoting listener**.
    ``` csharp
    ...

    .DefineRemotingListener(
        listenerBuilder => 
        {
            listenerBuilder.UseSettings(() => new FabricTransportRemotingListenerSettings()));
        })
    
    ...
    ``` 

    More details is available on [wiki][8].

* Support for customization of [KestrelServerOptions](https://docs.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.server.kestrel.kestrelserveroptions?view=aspnetcore-1.1) when configuring **aspnetcore listener** to use Kestrel.
    ``` csharp
    ...

    .DefineAspNetCoreListener(
        listenerBuilder => 
        {
            listenerBuilder.UseKestrel(options => { /* configure options */ }); 
        })
    
    ...
    ``` 

## Version 1.0

### Announcements

* We are released!

### Breaking Changes

* Renamed `.UseEndpointName(...)` to `.UseEndpoint(...)` for both **aspnetcore** and **remoting** listeners.

## Version 0.9.4-alpha

### Breaking Changes

* Replace `ConfigureStatefulService(...)` and `ConfigureStatelessService(...)` with `DefineStatefulService(...)` and `DefineStatelessService(...)` methods. This is related to the updated behavior of these methods - previously their behavior was additive and used to configure single stateful or stateless service, now each call to `Define*Service(...)` would result in a separate service configuration flow. In general this allows to configure multiple services from the same code package in one place ([article][7]).
* Removed `ConfigureDependencies(...)` from **aspnetcore** listener because there is no generic way to override `IServiceCollection` used by `WebHostBuilder`.

### New

* A way to override dependencies container used in **service**, **delegate** and **remoting** listeners by calling `UseDependencies(...)`.
* A way to define a **delegate** to execute in service `RunAsync(...)` method ([article][6])

## Version 0.8.2-alpha

### Fixed

* A bug when ServiceType was registered multiple times ([issue][5])

## Version 0.8.1-alpha

### Announcement

* Now this package is integrates into [HostBuilder][4] and allows easy-to-use configuration flow for Reliable Services
* Renamed project to **CoherentSolutions.Extensions.Hosting.ServiceFabric** 

## Version 0.7.2-alpha

### New

* Support for Service Remoting
* Support for Hierarchical Services Registration when configuring Stateful or Stateless Service ([article][3])

## Version 0.6.3-alpha

### Fixed

* A bug when minimal configuration of `IWebHost` throw an exception ([issue][2])

## Version 0.6.2-alpha

### New

* Support for Microsoft.Extensions.Logging event redirection to ETW ([article][1]).

## Version 0.5.1-alpha

### Announcement

* The initial release. 

[1]: https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/Integration#microsoftextensionslogging---built-in-iloggerprovider
[2]: https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/issues/6
[3]: https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/Hierarchical-Services-Registration
[4]: https://docs.microsoft.com/en-us/aspnet/core/fundamentals/host/generic-host?view=aspnetcore-2.1
[5]: https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/issues/30
[6]: https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/Defining-Delegates
[7]: https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/Defining-Services#defining-multiple-services
[8]: https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/Defining-Listeners#defining-a-remoting-listener
## Contents

* [Defining **aspnetcore listener**](https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/Defining-Listeners#defining-aspnetcore-listener)
* [Defining **remoting listener**](https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/Defining-Listeners#defining-a-remoting-listener)

## Defining **aspnetcore listener**

**aspnetcore listener** building block represents a configuration of `IWebHost` with additions required to integrate with Service Fabric. It is defined using `DefineAspNetCoreListener(...)` method that accepts a delegate used to setup **aspnetcore listener** using `listenerBuilder`.

``` csharp
new HostBuilder()
    .DefineStatefulService(
        serviceBuilder => 
        { 
            serviceBuilder.DefineAspNetCoreListener(listenerBuilder => { ... });
        })
    .Build()
    .Run()
```

The `listenerBuilder` is implements various methods for setting up a `IWebHost` execution inside of Service Fabric. 

* `UseEndpoint(...)` is used to set the name of endpoint resource defined in the `ServiceManifest.xml`. Setting the endpoint automatically instructs infrastructure to use the configuration from the endpoint resource and set the Service Fabric listener's name to the name of endpoint resource.
    ``` csharp
    ...

    .DefineAspNetCoreListener(
        listenerBuilder => 
        {
            listenerBuilder.UseEndpoint("ServiceEndpoint");
        })
    
    ...
    ``` 

* `UseUniqueServiceUrlIntegration()` is used to set Service Fabric integration options to use [Unique Url][1] strategy. This setting correlate with `UseReverseProxyIntegration()` so only one of them is used.
    ``` csharp
    ...

    .DefineAspNetCoreListener(
        listenerBuilder => 
        {
            listenerBuilder.UseUniqueServiceUrlIntegration();
        })
    
    ...
    ```

* `UseReverseProxyIntegration()` is used to set Service Fabric integration options to use [Reverse Proxy][1] strategy. This setting correlate with `UseUniqueServiceUrlIntegration()` so only one of them is used.
    ``` csharp
    ...

    .DefineAspNetCoreListener(
        listenerBuilder => 
        {
            listenerBuilder.UseReverseProxyIntegration();
        })
    
    ...
    ``` 

* `UseKestrel()` is used to set type of `ICommunicationListener` to [KestrelCommunicationListener](https://docs.microsoft.com/en-us/dotnet/api/microsoft.servicefabric.services.communication.aspnetcore.kestrelcommunicationlistener?view=azure-dotnet). The method accepts configuration delegate to customize [KestrelServerOptions](https://docs.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.server.kestrel.kestrelserveroptions?view=aspnetcore-2.0) used to initialize listener.

    > **WARNING**    
    >
    > This API overload "_with options_" **isn't** available yet. It is expected to be included in the nearest release.

    ``` csharp
    ...

    .DefineAspNetCoreListener(
        listenerBuilder => 
        {
            listenerBuilder.UseKestrel();
            listenerBuilder.UseKestrel(options => { ... }) // <-- 'with options';
        })

    ...
    ```

* `UseHttpSys()` is used to set type of `ICommunicationListener` to [HttpSysCommunicationListener](https://github.com/Microsoft/service-fabric-aspnetcore/blob/develop/src/Microsoft.ServiceFabric.AspNetCore.HttpSys/HttpSysCommunicationListener.cs). The method accepts configuration delegate to customize [HttpSysOptions](https://docs.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.server.httpsys.httpsysoptions?view=aspnetcore-2.1) used to initialize listener.

    > **WARNING**    
    >
    > This API **isn't** available yet. It is expected to be included in the nearest release.

    ``` csharp
    ...

    .DefineAspNetCoreListener(
        listenerBuilder => 
        {
            listenerBuilder.UseHttpSys();
            listenerBuilder.UseHttpSys(options => { ... }) // <-- 'with options';
        })

    ...
    ```

* `ConfigureWebHost(...)` is used to setup a delegate for `IWebHost` configuration using standard **aspnetcore** methods.
    ``` csharp
    ...

    .DefineAspNetCoreListener(
        listenerBuilder => 
        {
            listenerBuilder.ConfigureWebHost(webHostBuilder => { ... })
        })

    ...
    ```
    
    It is important to note that some of `IWebHostBuilder` configuration is implicitly overridden by other methods of **aspnetcore listener** builder. 

    Method | Description
    --- | --- 
    UseUrls | Is automatically overriden by the information read from the `ServiceManifest.xml` endpoint information.
    UseServiceFabricIntegration | Is overriden by calls to **aspnetcore listener**'s methods: `UseUniqueServiceUrlIntegration()` and `UseReverseProxyIntegration()`.

## Defining a **remoting listener**

**remoting listener** building block represents a configuration of Service Fabric Remoting V2 communication endpoint. It is defined using `DefineRemotingListener(...)` method that accepts a delegate used to setup **remoting listener** using `listenerBuilder`.

``` csharp
new HostBuilder()
    .DefineStatefulService(
        serviceBuilder => 
        { 
            serviceBuilder.DefineRemotingListener(listenerBuilder => { ... });
        })
    .Build()
    .Run()
```

The `listenerBuilder` is implements various methods for setting up Remoting V2 communication endpoint. 

* `UseEndpoint(...)` is used to set the name of endpoint resource defined in the `ServiceManifest.xml`. Setting the endpoint automatically instructs infrastructure to use the configuration from the endpoint resource and set the Service Fabric listener's name to the name of endpoint resource.
    ``` csharp
    ...

    .DefineRemotingListener(
        listenerBuilder => 
        {
            listenerBuilder.UseEndpoint("ServiceEndpoint");
        })
    
    ...
    ``` 

* `UseSettings(...)` is used to set custom [FabricTransportRemotingListenerSettings](https://docs.microsoft.com/en-us/dotnet/api/microsoft.servicefabric.services.remoting.fabrictransport.runtime.fabrictransportremotinglistenersettings?view=azure-dotnet).

    > **WARNING**    
    >
    > This API **isn't** available yet. It is expected to be included in the nearest release.

    ``` csharp
    ...

    .DefineRemotingListener(
        listenerBuilder => 
        {
            listenerBuilder.UseSettings(() => new FabricTransportRemotingListenerSettings()));
        })
    
    ...
    ``` 

    It is important to note that some of the properties of `FabricTransportRemotingListenerSettings` are implicitly overridden by other methods of **remoting listener** builder. 

    Method | Overrides
    --- | --- 
    UseEndpoint | EndpointResourceName

* `UseImplementation<TImplementation>(...)` is used to set the remoting actions implementation. The implementation can be specified either as 'type', 'factory function' or 'factory function with dependency injection'.

    > **WARNING**    
    >
    > This API overload "_factory function with dependency injection_" **isn't** available yet. It is expected to be included in the nearest release.

    The implementation consists from the _implementation interface_ and _implementation class_.

    The _implementation interface_ is always inherited from [IService](https://docs.microsoft.com/en-us/dotnet/api/microsoft.servicefabric.services.remoting.iservice?view=azure-dotnet).

    ``` csharp
    public interface IApiService : IService
    {
        Task<string> GetVersionAsync();
    }
    ```

    The _implementation class_ implements the _implementation interface_.

    ``` csharp
    public class ApiServiceImpl : IApiService
    {
        public Task<string> GetVersionAsync()
        {
            return Task.FromResult("1.0");
        }
    }
    ```

    The implementation can be specified either as 'type' or as 'factory function'.

    ``` csharp
    ...

    .DefineRemotingListener(
        listenerBuilder => 
        {
            listenerBuilder.UseImplementation<ApiServiceImpl>(); // <-- as 'type'
            listenerBuilder.UseImplementation<ApiServiceImpl>(() => new ApiServiceImpl()); // <-- as 'factory function'
            listenerBuilder.UseImplementation<ApiServiceImpl>(provider => new ApiServiceImpl()); // <-- as 'factory function with dependency injection'
        })
    
    ...
    ``` 

    When implementation is specified as a type dependency injection is used to fullfil class constructor arguments.

    ``` csharp
    ...

    public class ApiServiceImpl : IApiService
    {
        public ApiServiceImpl(ServiceContext context, ICustomService service) { ... }
    }
    
    ...

    listenerBuilder.UseImplementation<ApiServiceImpl>();

    ...
    ```

    In this example `ServiceContext` and `ICustomService` will be resolved through [Listener Level](https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/Understanding-Dependency-Injection#listener-level) dependency injection container.

* `UseSerializationProvider<TSerializationProvider>(...)` is used to set custom [IServiceRemotingMessageSerializationProvider](https://docs.microsoft.com/en-us/dotnet/api/microsoft.servicefabric.services.remoting.v2.iserviceremotingmessageserializationprovider?view=azure-dotnet) serialization provider. The serialization provider can be specified either as 'type', 'factory function' or 'factory function with dependency injection'.

    > **WARNING**    
    >
    > This API overload "_factory function with dependency injection_" **isn't** available yet. It is expected to be included in the nearest release.

    ``` csharp
    ...

    .DefineRemotingListener(
        listenerBuilder => 
        {
            listenerBuilder.UseSerializationProvider<TSerializationProvider>(); // <-- as 'type'
            listenerBuilder.UseSerializationProvider<TSerializationProvider>(() => new SerializationProviderImpl()); // <-- as 'factory function'
            listenerBuilder.UseSerializationProvider<TSerializationProvider>(provider => new SerializationProviderImpl()); // <-- as 'factory function with dependency injection'
        })
    
    ...
    ```

    When serialization provider is specified as a type dependency injection is used to fullfil class constructor arguments.

    ``` csharp
    ...

    public class SerializationProviderImpl : IServiceRemotingMessageSerializationProvider
    {
        public SerializationProviderImpl(ServiceContext context, ICustomService service) { ... }
    }
    
    ...

    listenerBuilder.UseImplementation<SerializationProviderImpl>();

    ...
    ```

    In this example `ServiceContext` and `ICustomService` will be resolved through [Listener Level](https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/Understanding-Dependency-Injection#listener-level) dependency injection container.

    
* `UseHandler<THandler>(...)` is used to set custom [IServiceRemotingMessageHandler](https://docs.microsoft.com/en-us/dotnet/api/microsoft.servicefabric.services.remoting.v2.runtime.iserviceremotingmessagehandler?view=azure-dotnet) message handler. The message handler can be specified either as 'type', 'factory function' or 'factory function with dependency injection'.

    > **WARNING**    
    >
    > This API **isn't** available yet. It is expected to be included in the nearest release.

    ``` csharp
    ...

    .DefineRemotingListener(
        listenerBuilder => 
        {
            listenerBuilder.UseHandler<THandler>(); // <-- as 'type'
            listenerBuilder.UseHandler<THandler>(() => new HandlerImpl()); // <-- as 'factory function'
            listenerBuilder.UseHandler<THandler>(provider => new HandlerImpl()); // <-- as 'factory function with dependency injection'
        })
    
    ...
    ```

    When message handler is specified as a type dependency injection is used to fullfil class constructor arguments. Because usually message handler implementation requires remoting interface implementation several special injections are available when resolving message handler: injection via [IService](https://docs.microsoft.com/en-us/dotnet/api/microsoft.servicefabric.services.remoting.iservice?view=azure-dotnet) and by implementation class.

    ``` csharp
    ...

    public class MessageHandlerImpl : IServiceRemotingMessageSerializationProvider
    {
        public MessageHandlerImpl(
            ServiceContext context, 
            ICustomService service, 
            IService remotingImplementationByIService,
            ApiServiceImpl remotingImplementationByClass) 
        { 
            ... 
        }
    }
    
    ...

    listenerBuilder.UseImplementation<MessageHandlerImpl>();

    ...
    ```

    In this example `ServiceContext`, `ICustomService` and `IService` will be resolved through [Listener Level](https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/Understanding-Dependency-Injection#listener-level) dependency injection container. It is worth mentioning that `remotingImplementationByIService` and `remotingImplementationByClass` are the same class instance.
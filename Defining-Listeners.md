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

* `UseKestrel()` is used to set type of `ICommunicationListener` to [KestrelCommunicationListener](https://docs.microsoft.com/en-us/dotnet/api/microsoft.servicefabric.services.communication.aspnetcore.kestrelcommunicationlistener?view=azure-dotnet).
    ``` csharp
    ...

    .DefineAspNetCoreListener(
        listenerBuilder => 
        {
            listenerBuilder.UseKestrel();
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
            /*
                When implementation is specified as 'type' then all its dependencies (i.e. constructor arguments) 
                are resolved using **Listener Level** dependency injection container.
            */
            listenerBuilder.UseImplementation<ApiServiceImpl>(); // <-- as 'type'
            listenerBuilder.UseImplementation<ApiServiceImpl>(() => new ApiServiceImpl()); // <-- as 'factory function'
            listenerBuilder.UseImplementation<ApiServiceImpl>(provider => new ApiServiceImpl()); // <-- as 'factory function with dependency injection'
        })
    
    ...
    ``` 

* `UseSerializer<TSerializer>(...)` is used to set custom [IServiceRemotingMessageSerializationProvider](https://docs.microsoft.com/en-us/dotnet/api/microsoft.servicefabric.services.remoting.v2.iserviceremotingmessageserializationprovider?view=azure-dotnet) serializer. The serializer can be specified either as 'type', 'factory function' or 'factory function with dependency injection'.

    > **WARNING**    
    >
    > This API overload "_factory function with dependency injection_" **isn't** available yet. It is expected to be included in the nearest release.

    ``` csharp
    ...

    .DefineRemotingListener(
        listenerBuilder => 
        {
            /*
                When serializer is specified as 'type' then all its dependencies (i.e. constructor arguments) 
                are resolved using **Listener Level** dependency injection container.
            */
            listenerBuilder.UseSerializer<TSerializer>(); // <-- as 'type'
            listenerBuilder.UseSerializer<TSerializer>(() => new SerializerImpl()); // <-- as 'factory function'
            listenerBuilder.UseSerializer<TSerializer>(provider => new SerializerImpl()); // <-- as 'factory function with dependency injection'
        })
    
    ...
    ```

    
* `UseHandler<THandler>(...)` is used to set custom [IServiceRemotingMessageHandler](ttps://docs.microsoft.com/en-us/dotnet/api/microsoft.servicefabric.services.remoting.v2.runtime.iserviceremotingmessagehandler?view=azure-dotnet) message handler. The message handler can be specified either as 'type', 'factory function' or 'factory function with dependency injection'.

    > **WARNING**    
    >
    > This API **isn't** available yet. It is expected to be included in the nearest release.

    ``` csharp
    ...

    .DefineRemotingListener(
        listenerBuilder => 
        {
            /*
                When handler is specified as 'type' then all its dependencies (i.e. constructor arguments) 
                are resolved using **Listener Level** dependency injection container.

                The implementation is registered in the container for all interfaces inherited
                from 'IService' interface including 'IService' interface.
            */
            listenerBuilder.UseHandler<THandler>(); // <-- as 'type'
            listenerBuilder.UseHandler<THandler>(() => new HandlerImpl()); // <-- as 'factory function'
            listenerBuilder.UseHandler<THandler>(provider => new HandlerImpl()); // <-- as 'factory function with dependency injection'
        })
    
    ...
    ```
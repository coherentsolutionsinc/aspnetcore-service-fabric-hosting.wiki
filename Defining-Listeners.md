The **listener** building block represents a configuration of Service Fabric service endpoint configuration is started using  `DefineAspNetCoreListener(...)`:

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

...  or `DefineRemotingListener(...)` method:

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

## Linking endpoint configuration to endpoint declaration

Despite the type of listener is being configured it's configuration **has to be** linked to the one of the endpoints declared in `ServiceManifest.xml`. 

> **Warning**
>
> _Only one listener can be linked to single endpoint_

This is done by calling `UseEndpoint(...)` method.

``` xml
<ServiceManifest Name="ServicePkg" Version="1.0.0">
    <Resources>
        <Endpoints>
            <Endpoint Name="ServiceEndpoint" ... />
        </Endpoints>
    </Resources>
</ServiceManifest>
```

``` csharp
...

.DefineAspNetCoreListener(
    listenerBuilder => 
    {
        listenerBuilder.UseEndpoint("ServiceEndpoint");
    })

...
```

> **Warning**
>
> _Linking to endpoint also automatically instructs infrastructure to consume configuration of the endpoint resource declared in  `ServiceManifest.xml` and set the name of the `ICommunicationListener` to the name of the endpoint resource._

You can configure more than one listener. This is done using configuration in `ServiceManifest.xml` and by multiple calls to `DefineAspNetCoreListener(...)` and `DefineRemotingListener(...)` methods.

``` xml
<ServiceManifest Name="ServicePkg" Version="1.0.0">
    <Resources>
        <Endpoints>
            <Endpoint Name="ServiceEndpoint1" ... />
            <Endpoint Name="ServiceEndpoint2" ... />
        </Endpoints>
    </Resources>
</ServiceManifest>
```

``` csharp
...

.DefineAspNetCoreListener(
    listenerBuilder => 
    {
        listenerBuilder.UseEndpoint("ServiceEndpoint1");
    })
.DefineRemotingListener(
    listenerBuilder => 
    {
        listenerBuilder.UseEndpoint("ServiceEndpoint2");
    })

...
```

## Configuring ASP.NET Core listener

The configuration starts using `DefineAspNetCoreListener(...)` method:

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

The listener can be configured to use `Kestrel` or `HttpSys` server implementation using `UseKestrel(...)` or `UseHttpSys(...)` methods:

``` csharp
...

.DefineAspNetCoreListener(
    listenerBuilder => 
    {
        listenerBuilder.UseKestrel();
        listenerBuilder.UseKestrel(options => { ... }) // <-- 'with options';
        listenerBuilder.UseHttpSys();
        listenerBuilder.UseHttpSys(options => { ... }) // <-- 'with options';
    })

...
```

Both methods have a separate overload that allows to specify particular [KestrelServerOptions](https://docs.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.server.kestrel.kestrelserveroptions?view=aspnetcore-2.0) or [HttpSysOptions](https://docs.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.server.kestrel.kestrelserveroptions?view=aspnetcore-2.0) options.

> **Warning**
>
> _This settings implicitly overrides `IWebHost` server even if it was explicitly defined inside ConfigureWebHost(...) method._

The Service Fabric [middleware](https://docs.microsoft.com/en-us/azure/service-fabric/service-fabric-reliable-services-communication-aspnetcore#service-fabric-integration-middleware) can be installed using `UseUniqueServiceUrlIntegration(...)` or `UseReverseProxyIntegration(...)` methods.

``` csharp
...

.DefineAspNetCoreListener(
    listenerBuilder => 
    {
        listenerBuilder.UseUniqueServiceUrlIntegration();
    })
.DefineAspNetCoreListener(
    listenerBuilder => 
    {
        listenerBuilder.UseReverseProxyIntegration();
    })

...
```

> **Warning**
>
> Only one middleware can be installed per listener.

The `IWebHost` is configured using `ConfigureWebHost(...)` method:

``` csharp
...

.DefineAspNetCoreListener(
    listenerBuilder => 
    {
        listenerBuilder.ConfigureWebHost(webHostBuilder => { ... })
    })

...
```

When configuring `IWebHost` it is important to remember that it will be executed within Service Fabric and therefore some of the configuration will be set by the infrastructure.    

Here is a table a methods overrides:

Method | Description
--- | --- 
UseUrls | Calls to `UseUrls` are overridden by the information of the endpoint resource from `ServiceManifest.xml`.
UseKestrel | Calls to `UseKestrel` are overridden by usage of `listenerBuilder.UseKestrel()` or `listenerBuilder.UseHttpSys()`.
UseHttpSys | Calls to `UseHttpSys` are overridden by usage of `listenerBuilder.UseKestrel()` or `listenerBuilder.UseHttpSys()`.
UseServiceFabricIntegration | Calls to `UseServiceFabricIntegration` are overridden by usage`listenerBuilder.UseUniqueServiceUrlIntegration()` or `listenerBuilder.UseReverseProxyIntegration()`.

## Configuring Remoting listener

The configuration starts using `DefineRemotingListener(...)` method:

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

### Using custom FabricTransportRemotingListenerSettings

You can customize [FabricTransportRemotingListenerSettings](https://docs.microsoft.com/en-us/dotnet/api/microsoft.servicefabric.services.remoting.fabrictransport.runtime.fabrictransportremotinglistenersettings?view=azure-dotnet) using `UseSettings(...)` method:

``` csharp
...

.DefineRemotingListener(
    listenerBuilder => 
    {
        listenerBuilder.UseSettings(() => new FabricTransportRemotingListenerSettings()));
    })

...
``` 

It is important to remember when providing custom `FabricTransportRemotingListenerSettings` that some of the settings will be set by the infrastructure.    

Here is a table a methods overrides:

Property | Overrides
--- | --- 
EndpointResourceName | Value of `EndpointResourceName` property is overridden by call to `listenerBuilder.UseEndpoint(...)` method.

### Using custom IServiceRemotingMessageSerializationProvider

You can use custom [IServiceRemotingMessageSerializationProvider](https://docs.microsoft.com/en-us/dotnet/api/microsoft.servicefabric.services.remoting.v2.iserviceremotingmessageserializationprovider?view=azure-dotnet) to be used for remoting communication serialization / deserialization. 

This is done using `UseSerializationProvider<TSerializationProvider>(...)` method:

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

The `UseSerializationProvider<TSerializationProvider>(...)` method has multiple overloads to configure custom serialization provider as `type`, `factory function` or `factory function` with `dependency injection`. 

### Using custom IServiceRemotingMessageHandler

You can use custom [IServiceRemotingMessageHandler](https://docs.microsoft.com/en-us/dotnet/api/microsoft.servicefabric.services.remoting.v2.runtime.iserviceremotingmessagehandler?view=azure-dotnet) to be used for remoting messages handling.

This is done using `UseHandler<THandler>(...)` method:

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

This `UseHandler<THandler>(...)` method has multiple overloads to configure custom message handler as `type`, `factory function` or `factory function` with `dependency injection`. 

The implementation of `IServiceRemotingMessageHandler` requires and instance of remoting API implementation. When the message handler is configured as `type` or `factory function with dependency injection` then remoting API implementation instance can be obtained using dependency injection either by requesting `IService` or remoting API implementation dependency.

``` csharp
...

public class MessageHandlerImpl : IServiceRemotingMessageHandler
{
    public MessageHandlerImpl(
        IService asIService,
        ApiServiceImpl asImplementationType) 
    { 
        ... 
    }
}

...

.DefineRemotingListener(
    listenerBuilder => 
    {
        listenerBuilder.UseImplementation<MessageHandlerImpl>();
        listenerBuilder.UseImplementation<MessageHandlerImpl>(
            provider => new MessageHandlerImpl(
                provider.GetService<IService>(), 
                provider.GetService<ApiServiceImpl>()));
    })

...
```

### Configuring implementation

The remoting implementation consists from an `interface` inherited from `IService` and implementation `class`.

``` csharp
public interface IApiService : IService
{
    Task<string> GetVersionAsync();
}
```

``` csharp
public class ApiServiceImpl : IApiService
{
    public ApiServiceImpl(ServiceContext context, ICustomService service) 
    { 
        ... 
    }

    public Task<string> GetVersionAsync()
    {
        return Task.FromResult("1.0");
    }
}
```

The implementation is set using `UseImplementation<TImplementation>(...)` method:

``` csharp
...

.DefineRemotingListener(
    listenerBuilder => 
    {
        listenerBuilder.UseImplementation<ApiServiceImpl>(); // <-- as 'type'
        listenerBuilder.UseImplementation<ApiServiceImpl>(() => new ApiServiceImpl(...)); // <-- as 'factory function'
        listenerBuilder.UseImplementation<ApiServiceImpl>(provider => new ApiServiceImpl(...)); // <-- as 'factory function with dependency injection'
    })

...
``` 

This `UseImplementation<TImplementation>(...)` method has multiple overloads to configure remoting API implementation as `type`, `factory function` or `factory function` with `dependency injection`. 
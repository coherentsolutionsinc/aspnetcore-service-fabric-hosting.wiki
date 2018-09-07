Listener (or **listener** building block) represents a configuration of Service Fabric service endpoint. How this endpoint is defined and configured depends on the way how this request are to be handled. Currently there are two types of listeners: **AspNetCoreListener** and **RemotingListener**

# AspNetCoreListener

AspNetCoreListener (or **aspnetcore listener** building block) represents a `IWebHost` configured to be exposed as Service Fabric service endpoint. The AspNetCoreListener is defined using `DefineAspNetCoreListener(...)` method. This method accepts configuration action where all AspNetCoreListener configuration is done.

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

AspNetCoreListener configuration is done using `listenerBuilder`. This builder configures integration of `IWebHost` into Service Fabric.

## UseEndpoint(...)

Sets the endpoint resource represented by AspNetCoreListener (default: **none**). The name of endpoint resource can be found in `ServiceManifest.xml`.

**ServiceManifest.xml**

``` xml
<ServiceManifest Name="ServicePkg" Version="1.0.0">
    <Resources>
        <Endpoints>
            <Endpoint Name="ServiceEndpoint" ... />
        </Endpoints>
    </Resources>
</ServiceManifest>
```

**Program.cs**

``` csharp
// Example: Set AspNetCoreListener endpoint to the endpoint resource from ServiceManifest.xml.
//
// **WARNING**: Setting the AspNetCoreListener endpoint also automatically instructs infrastructure 
//              to consume configuration of the endpoint resource from ServiceManifest.xml 
//              and set the name of the ICommunicationListener to the name of the endpoint resource.

...

.DefineAspNetCoreListener(
    listenerBuilder => 
    {
        listenerBuilder.UseEndpoint("ServiceEndpoint");
    })

...
```

## UseUniqueServiceUrlIntegration()

Sets Service Fabric [middleware](https://docs.microsoft.com/en-us/azure/service-fabric/service-fabric-reliable-services-communication-aspnetcore#service-fabric-integration-middleware) to use unique URLs strategy.

``` csharp
// Example: Setting Service Fabric middleware to use unique URLs strategy.
//
// **WARNING**: This settigs overrides **UseReverseProxyIntegration()**.

...

.DefineAspNetCoreListener(
    listenerBuilder => 
    {
        listenerBuilder.UseUniqueServiceUrlIntegration();
    })

...
```

## UseReverseProxyIntegration()

Sets Service Fabric middleware to use reverse proxy strategy.

``` csharp
// Example: Setting Service Fabric middleware to use reverse proxy strategy.
//
// **WARNING**: This settigs overrides **UseUniqueServiceUrlIntegration()**.

...

.DefineAspNetCoreListener(
    listenerBuilder => 
    {
        listenerBuilder.UseReverseProxyIntegration();
    })

...
``` 

## UseKestrel()

Configures AspNetCoreListener to expose `IWebHost` using Kestrel server (using [KestrelCommunicationListener](https://docs.microsoft.com/en-us/dotnet/api/microsoft.servicefabric.services.communication.aspnetcore.kestrelcommunicationlistener?view=azure-dotnet)). 

The method has an overload that accepts an instance of [KestrelServerOptions](https://docs.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.server.kestrel.kestrelserveroptions?view=aspnetcore-2.0). The options are then used to configure Kestrel server.

``` csharp
// Example: Configuring AspNetCoreListener to use Kestrel server by using different method overloads.
//
// **WARNING**: This settings implicitely overrides IWebHost server even if it was
//              explicetely defined inside ConfigureWebHost(...) method.
...

.DefineAspNetCoreListener(
    listenerBuilder => 
    {
        listenerBuilder.UseKestrel();
        listenerBuilder.UseKestrel(options => { ... }) // <-- 'with options';
    })

...
```

## UseHttpSys()

Configures AspNetCoreListener to expose `IWebHost` using HttpSys server (using [HttpSysCommunicationListener](https://github.com/Microsoft/service-fabric-aspnetcore/blob/develop/src/Microsoft.ServiceFabric.AspNetCore.HttpSys/HttpSysCommunicationListener.cs)). 

The method has an overload that accepts an instance of [HttpSysOptions](https://docs.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.server.kestrel.kestrelserveroptions?view=aspnetcore-2.0). This options are then used to configure HttpSys server.

``` csharp
// Example: Configures AspNetCoreListener to use HttpSys server by using different method overloads.
//
// **WARNING**: This settings implicitely overrides IWebHost server even if it was
//              explicetely defined inside ConfigureWebHost(...) method.

...

.DefineAspNetCoreListener(
    listenerBuilder => 
    {
        listenerBuilder.UseHttpSys();
        listenerBuilder.UseHttpSys(options => { ... }) // <-- 'with options';
    })

...
```

## ConfigureWebHost(...)

Configures `IWebHost` using `IWebHostBuilder`. 

``` csharp
// Example: Configure IWebHost through IWebHostBuilder.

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

# RemotingListener

RemotingListener (or **remoting listener** building block) represents configuration of [Service Fabric Remoting V2](https://docs.microsoft.com/en-us/azure/service-fabric/service-fabric-reliable-services-communication-remoting) endpoint. The RemotingListener is defined using `DefineRemotingListener(...)` method. This method accepts configuration action where all RemotingListener configuration is done.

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

DefineRemotingListener configuration is done using `listenerBuilder`.

## UseEndpoint(...)

Sets the endpoint resource represented by RemotingListener (default: **none**). The name of endpoint resource can be found in `ServiceManifest.xml`.

**ServiceManifest.xml**

``` xml
<ServiceManifest Name="ServicePkg" Version="1.0.0">
    <Resources>
        <Endpoints>
            <Endpoint Name="ServiceEndpoint" ... />
        </Endpoints>
    </Resources>
</ServiceManifest>
```

**Program.cs**

``` csharp
// Example: Set RemotingListener endpoint to the endpoint resource from ServiceManifest.xml.
//
// **WARNING**: Setting the RemotingListener endpoint also automatically instructs infrastructure 
//              to consume configuration of the endpoint resource from ServiceManifest.xml 
//              and set the name of the ICommunicationListener to the name of the endpoint resource.

...

.DefineRemotingListener(
    listenerBuilder => 
    {
        listenerBuilder.UseEndpoint("ServiceEndpoint");
    })

...
```

## UseSettings(...)

Sets the instance of [FabricTransportRemotingListenerSettings](https://docs.microsoft.com/en-us/dotnet/api/microsoft.servicefabric.services.remoting.fabrictransport.runtime.fabrictransportremotinglistenersettings?view=azure-dotnet) to be used by remoting listener (default: **new FabricTransportRemotingListenerSettings()**)

``` csharp
// Example: Configure RemotingListener settings.

...

.DefineRemotingListener(
    listenerBuilder => 
    {
        listenerBuilder.UseSettings(() => new FabricTransportRemotingListenerSettings()));
    })

...
``` 

When providing custom `FabricTransportRemotingListenerSettings` it is important to remember that some of the settings will be set by the infrastructure.    

Here is a table a methods overrides:

Property | Overrides
--- | --- 
EndpointResourceName | Value of `EndpointResourceName` property is overridden by call to `listenerBuilder.UseEndpoint(...)` method.

## UseImplementation<TImplementation>(...)

Configures `IService` implementation. `IService` implementation consists from an `interface` inherited from `IService` interface and implementation `class`.

**IApiService.cs**

``` csharp
// Example: Remoting API interface.
//
// **WARNING**: Remoting API interface should be inherited from IService interface.
//              Please see https://docs.microsoft.com/en-us/dotnet/api/microsoft.servicefabric.services.remoting.iservice?view=azure-dotnet

public interface IApiService : IService
{
    Task<string> GetVersionAsync();
}
```

**ApiServiceImpl.cs**

``` csharp
// Example: Remoting API interface implementation.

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

This `UseImplementation<TImplementation>(...)` method has multiple overloads to configure remoting API implementation as `type`, `factory function` or `factory function` with `dependency injection`. 

``` csharp
// Example: Configuring remoting API implementation using different method overloads.
//
// **WARNING**: When remoting API implementation is configured as type then 
//              dependency injection is used to supply constructor parameters.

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

## UseSerializationProvider<TSerializationProvider>(...)

Sets the [IServiceRemotingMessageSerializationProvider](https://docs.microsoft.com/en-us/dotnet/api/microsoft.servicefabric.services.remoting.v2.iserviceremotingmessageserializationprovider?view=azure-dotnet) to be used for remoting communication serialization / deserialization.

This `UseSerializationProvider<TSerializationProvider>(...)` method has multiple overloads to configure custom serialization provider as `type`, `factory function` or `factory function` with `dependency injection`. 

``` csharp
// Example: Configuring custom IServiceRemotingMessageSerializationProvider using different method overloads.
//
// **WARNING**: When serialization provider is configured as type then 
//              dependency injection is used to supply constructor parameters.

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

## UseHandler<THandler>(...)

Sets the [IServiceRemotingMessageHandler](https://docs.microsoft.com/en-us/dotnet/api/microsoft.servicefabric.services.remoting.v2.runtime.iserviceremotingmessagehandler?view=azure-dotnet) to be used for remoting messages handling.

This `UseHandler<THandler>(...)` method has multiple overloads to configure custom message handler as `type`, `factory function` or `factory function` with `dependency injection`. 

``` csharp
// Example: Configuring custom IServiceRemotingMessageHandler using different method overloads.
//
// **WARNING**: When message handler is configured as type then 
//              dependency injection is used to supply constructor parameters.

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

The implementation of `IServiceRemotingMessageHandler` requires and instance of remoting API implementation. When the message handler is configured as `type` or `factory function with dependency injection` then remoting API implementation instance can be obtained using dependency injection either by requesting `IService` service or remoting API implementation service.

``` csharp
// Example: Obtaining remoting API implementation by requesting 
//          IService type and ApiServiceImpl type.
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
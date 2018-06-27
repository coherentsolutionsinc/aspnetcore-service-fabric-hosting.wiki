## Contents

* [Introduction](https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/Defining-Listeners#introduction)
* [Defining an AspNetCore Listener](https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/Defining-Listeners#defining-an-aspnetcore-listener)
* [Defining a Remoting Listener](https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/Defining-Listeners#defining-a-remoting-listener)

## Introduction

Service Fabric services supports multiple types of listeners that are able to work with different protocols - you can even define your own custom listener and protocol. At the same time there are types of listeners support by explicitly - **aspnetcore** listeners that eventually run aspnetcore application inside the process and **remoting** listeners that work using internal SF infrastructure.

## Defining an AspNetCore Listener

**aspnetcore** listener is configured as HTTP based listener and includes infrastructure related configuration as well as pure `IWebHost` configuration.

Configuration of **aspnetcore** listener is done using `listenerBuilder` accessible in configuration action.

Here is the list of available methods:

* `UseEndpointName(...)` is used to set the name of endpoint resource defined in the `ServiceManifest.xml`.
    ``` csharp
    ...

    .DefineAspNetCoreListener(
        listenerBuilder => 
        {
            listenerBuilder.UseEndpointName("ServiceEndpoint");
        })
    
    ...
    ``` 
    > Setting the endpoint **name** automatically instructs listener to use the configuration from the endpoint resource and set the listener name inside SF.

* `UseUniqueServiceUrlIntegration()` is used to integrate listener with SF by setting up [UniqueUrl][1] strategy
    ``` csharp
    ...

    .DefineAspNetCoreListener(
        listenerBuilder => 
        {
            listenerBuilder.UseUniqueServiceUrlIntegration();
        })
    
    ...
    ```
    > This setting correlate with `UseReverseProxyIntegration()`. In case if them both are specified the last one is used.

* `UseReverseProxyIntegration()` is used to integrate listener with SF by setting up [ReverseProxy][1] strategy
    ``` csharp
    ...

    .DefineAspNetCoreListener(
        listenerBuilder => 
        {
            listenerBuilder.UseReverseProxyIntegration();
        })
    
    ...
    ``` 
    > This setting correlate with `UseUniqueServiceUrlIntegration()`. In case if them both are specified the last one is used.

* `UseKestrel()` is used to configure the listener to use [KestrelCommunicationListener][2]
    ``` csharp
    ...

    .DefineAspNetCoreListener(
        listenerBuilder => 
        {
            listenerBuilder.UseKestrel();
        })

    ...
    ```
    > Kestrel server configuration is used by **default**. 

* `ConfigureWebHost(...)` is used to configure internal `IWebHostBuilder`
    ``` csharp
    ...

    .DefineAspNetCoreListener(
        listenerBuilder => 
        {
            listenerBuilder
                .ConfigureWebHost(
                    webHostBuilder => 
                    {
                        // web host configuration
                    })
        })

    ...
    ```

## Defining a Remoting Listener

Configuration of **remoting** listener is done using `listenerBuilder` accessible in configuration action.

> **CoherentSolutions.Extensions.Hosting.ServiceFabric** supports only Remoting V2 infrastructure.

Here is the list of available methods:

* `UseEndpointName(...)` is used to set the name of endpoint resource defined in the `ServiceManifest.xml`.
    ``` csharp
    ...

    .DefineRemotingListener(
        listenerBuilder => 
        {
            listenerBuilder.UseEndpointName("ServiceEndpoint");
        })
    
    ...
    ``` 
    > Setting the endpoint **name** automatically instructs listener to use the configuration from the endpoint resource and set the listener name inside SF.

* `UseImplementation<TImplementation>()` is used to set the listener implementation. **remoting** listener consists from two parts: interface and implementation. The interface defines methods to be called by a client while implementation contains the actual code to be executed.

    Here is the example of interface:

    ``` csharp
    public interface IApiService : IService
    {
        Task<string> GetVersionAsync();
    }
    ```

    This interface is inherited from [IService][3] interface which is **mandatory** requirement and defines a simple method `GetVersionAsync()` that should return something.

    The implementation of this interface looks like:

    ``` csharp
    public class ApiServiceImpl : IApiService
    {
        public Task<string> GetVersionAsync()
        {
            return Task.FromResult("1.0");
        }
    }
    ```

    Now `ApiServiceImpl` can be used to define remoting listener.

    ``` csharp
    ...

    .DefineRemotingListener(
        listenerBuilder => 
        {
            listenerBuilder.UseImplementation<ApiServiceImpl>();
        })
    
    ...
    ``` 
    > When implementation is specified as 'type' then all its dependencies (i.e. constructor arguments) are resolved using DI container.

    There is a way to specify implementation not as 'type' but as 'factory function'.

    ``` csharp
    ...

    .DefineRemotingListener(
        listenerBuilder => 
        {
            listenerBuilder.UseImplementation<ApiServiceImpl>(() => new ApiServiceImpl());
        })
    
    ...
    ``` 
    > When implementation is specified as 'factory function' then all its dependencies must be satisfied externally.

* `UseSerializer<TSerializer>(...)` is used to specify custom [IServiceRemotingMessageSerializationProvider][4] serializer to use.
    ``` csharp
    ...

    .DefineRemotingListener(
        listenerBuilder => 
        {
            listenerBuilder.UseSerializer<TSerializer>();
        })
    
    ...
    ``` 
    > When serializer is specified as 'type' then all its dependencies (i.e. constructor arguments) are resolved using DI container.

    There is a way to specify serializer not as 'type' but as 'factory function'.

     ``` csharp
    ...

    .DefineRemotingListener(
        listenerBuilder => 
        {
            listenerBuilder.UseSerializer<TSerializer>(() => /* serializer */);
        })
    
    ...
    ``` 
    > When serializer is specified as 'factory function' then all its dependencies must be satisfied externally.

[1]: https://docs.microsoft.com/en-us/azure/service-fabric/service-fabric-reliable-services-communication-aspnetcore#service-fabric-integration-middleware
[2]: https://docs.microsoft.com/en-us/dotnet/api/microsoft.servicefabric.services.communication.aspnetcore.kestrelcommunicationlistener?view=azure-dotnet
[3]: https://docs.microsoft.com/en-us/dotnet/api/microsoft.servicefabric.services.remoting.iservice?view=azure-dotnet
[4]: https://docs.microsoft.com/en-us/dotnet/api/microsoft.servicefabric.services.remoting.v2.iserviceremotingmessageserializationprovider?view=azure-dotnet

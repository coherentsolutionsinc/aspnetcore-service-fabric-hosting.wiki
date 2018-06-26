## Contents

* [Introduction](https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/Defining-Services#introduction)
* [Defining Single Service](https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/Defining-Services#defining-single-service)
* [Defining Multiple Services](https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/Defining-Services#defining-multiple-services)

## Introduction

Every Service Fabric service has to do several thing to run in Service Fabric:
1. It should register himself using `ServiceRuntime.RegisterServiceAsync(...)` method.
2. Have a special class inherited from `StatefulService` or `StatelessService` class that implements either `CreateServiceReplicaListeners(...)` | `CreateServiceInstanceListeners(...)` or `RunAsync(...)` or both of them depending on the service logic and capabilities.

When using **CoherentSolutions.Extensions.Hosting.ServiceFabric** this is no longer needed. **CoherentSolutions.Extensions.Hosting.ServiceFabric** provides two extension methods for `HostBuilder` class from [Microsoft.Extensions.Hosting][1] package - `DefineStatefulService(...)` and `DefineStatelessService(...)` that are used to define stateful and stateless services correspondingly.

No more words, let's just see it in action.

## Defining Single Service

Creating service configuration is the simplest thing ever. All you need is to invoke `DefineStatefulService(...)` or `DefineStatelessService(...)` method.

``` csharp
new HostBuilder()
    .DefineStatefulService(
        serviceBuilder =>
        {
            // service configuration
        })
    .Build()
    .Run()
```

All service related logic is concentrated in `serviceBuilder` accessible in configuration action.

Here are the list of available methods:

* `UseServiceType(...)` is used to set name of the service type replica or instance of what current configuration represents.
    ``` csharp
    ...

    .DefineStatefulService(
        serviceBuilder => 
        {
            serviceBuilder.UseServiceType("StatefulServiceType");
        })

    ...
    ```
    > **"StatefulServiceType"** is the name of stateful service defined in the `ServiceManifest.xml`

* `DefineDelegate(...)` is used to define a delegate that would be executed in services `RunAsync(...)` method after all listeners are opened and initialized. 
    ``` csharp
    ...

    .DefineStatefulService(
        serviceBuilder => 
        {
            serviceBuilder.DefineDelegate(delegateBuilder => { ... });
        })

    ...
    ```
    For capabilities of **delegateBuilder** please see [here][4]

* `DefineAspNetCoreListener(...)` is used to define a new **aspnetcore** based listener _(currently only listeners based on Kestrel server are supported)_.
    ``` csharp
    ...

    .DefineStatefulService(
        serviceBuilder => 
        {
            serviceBuilder.DefineAspNetCoreListener(aspNetListenerBuilder => { ... });
        })

    ...
    ``` 
    For capabilities of **aspNetListenerBuilder** please see [here][5]

* `DefineRemotingListener(...)` is used to define a new **remoting** based listener _(currently only listeners based on Kestrel server are supported)_. Remoting listener is used to allow communication through Service Fabric [Remoting V2][7]
    ``` csharp
    ...

    .DefineStatefulService(
        serviceBuilder => 
        {
            serviceBuilder.DefineRemotingListener(remotingListenerBuilder => { ... });
        })

    ...
    ``` 
    For capabilities of **remotingListenerBuilder** please see [here][6]

All of these allows you to define services with ease:

``` csharp
new HostBuilder()
    .DefineStatefulService(
        // Define stateful service
        serviceBuilder =>
        {
            serviceBuilder
                // of type "StatefulServiceType"
                .UseServiceType("StatefulServiceType")
                .DefineDelegate(
                    // and run BackgroundJob.Execute() on primary replica RunAsync(...)
                    delegateBuilder => 
                    { 
                        delegateBuilder.UseDelegate(() => BackgroundJob.Execute());
                    })
                .DefineAspNetCoreListener(
                    // with http endpoint powered by Kestrel server and ASP.NET Core Web API
                    aspNetListenerBuilder => 
                    {
                        aspNetListenerBuilder
                            // link it to "ServiceEndpoint" resource
                            .UseEndpointName("ServiceEndpoint")
                            .ConfigureWebHost(
                                // and configure it
                                webHostBuilder =>
                                {
                                    webHostBuilder.UseStartup<Startup>();
                                });
                    })
                .DefineRemotingListener(
                    // with remoting endpoint powered by Service Fabric remoting
                    remotingListenerBuilder => 
                    {
                        remotingListenerBuilder
                            // link it to "ServiceEndpoint2"
                            .UseEndpointName("ServiceEndpoint2")
                            // and use instance of RemotingImplementation class to handle requests
                            .UseImplementation<RemotingImplementation>();
                    });
        })
    .Build()
    .Run()
```

You can found sample application [here][8]

## Defining Multiple Services

Almost all the time each service project contains a source code for only one service (and this is the right thing) but sometimes there is a need to have two different services in Service Fabric while still having the same code in a single service project.

> **Developer's comment:**
>
> This can happen by a various of reasons. Imagine a monolithic application that is in process of migration to micro-services architecture. At some point of time it is already able to separate "services" but isn't able to separate code.

Creating multiple service configuration is the simplest thing ever. All you need is to invoke `DefineStatefulService(...)` or `DefineStatelessService(...)` methods multiple times!

``` csharp
new HostBuilder()
    .DefineStatefulService(
        serviceBuilder =>
        {
            // service configuration
        })
    .DefineStatelessService(
        serviceBuilder =>
        {
            // service configuration
        })
    .Build()
    .Run()
```

> **Developer's comment:**
>
> When configuring multiple services and some of this services use [shared process][9] hosting model then all their `static` variables and instance are shared too.

You can found sample application [here][8]

[1]:  https://www.nuget.org/packages/Microsoft.Extensions.Hosting
[2]:  https://docs.microsoft.com/en-us/aspnet/core/fundamentals/host/generic-host?view=aspnetcore-2.1
[4]:  https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/Defining-Delegates
[5]:  https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/Defining-Listeners#defining-an-aspnetcore-listener
[6]:  https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/Defining-Listeners#defining-a-remoting-listener
[7]:  https://docs.microsoft.com/en-us/azure/service-fabric/service-fabric-reliable-services-communication-remoting
[8]:  https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/tree/master/samples/defining-service
[9]:  https://docs.microsoft.com/en-us/azure/service-fabric/service-fabric-hosting-model
[11]: https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/Defining-Services#introduction
[12]: https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/Defining-Services#defining-single-service
[13]: https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/Defining-Services#defining-multiple-services
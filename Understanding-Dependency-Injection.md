## Contents

* [Introduction](https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/Understanding-Dependency-Injection#introduction)
* [Build-in Dependency Injection](https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/Understanding-Dependency-Injection#build-in-dependency-injection)
* [Hierarchical Dependency Injection](https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/Understanding-Dependency-Injection#hierarchical-dependency-injection)
* [Using Dependency Injection](https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/Understanding-Dependency-Injection#using-dependency-injection)
    * [Services Registration](https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/Understanding-Dependency-Injection#services-registration)
    * [Services Consumption](https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/Understanding-Dependency-Injection#services-consumption)

## Introduction

All _building blocks_ have integration with dependency injection flow. Some of the dependencies are managed automatically by the infrastructure while others can be registered in entry point setup. Some of _building blocks_ have support for customization of dependency injection container by replacing the actual implementation of `IServiceCollection` used underneath.  

## Build-in Dependency Injection

All _building blocks_ have certain services available by default. These services can be divided into a few categories:

* Root Level - these services are registered by `HostBuilder` and inside the `HostBuilder.ConfigureServices(...)` methods.
    * [IConfiguration](https://docs.microsoft.com/en-us/dotnet/api/microsoft.extensions.configuration.iconfiguration?view=aspnetcore-2.1)
    * [IHostingEnvironment](https://docs.microsoft.com/en-us/dotnet/api/microsoft.extensions.hosting.ihostingenvironment?view=aspnetcore-2.1)
        > **Developer's comment:**
        >
        > For **aspnetcore** listener there are two different registrations of `IHostingEnvironment`: 
        > * `Microsoft.Extensions.Hosting.IHostingEnvironment` from `HostBuilder` 
        > * `Microsoft.AspNetCore.Hosting.IHostingEnvironment` from `WebHostBuilder` 
        >
        > For **remoting** listener only `Microsoft.Extensions.Hosting.IHostingEnvironment` is registered.
    * More registration by `HostBuilder`.
* Service Level - these service are registered by the infrastructure and are specific to the service replica.
    * Base - these services are registered using base classes and instances.
        * [ServiceContext](https://docs.microsoft.com/en-us/dotnet/api/system.fabric.servicecontext?view=azure-dotnet)
        * [IServicePartition](https://docs.microsoft.com/en-us/dotnet/api/system.fabric.iservicepartition?view=azure-dotnet)
        * IServiceEventSource
            ``` csharp
            public interface IServiceEventSource
            {
                bool IsEnabled(EventLevel eventLevel);

                void Verbose<T>(int eventId, string eventName, string eventCategoryName, string eventMessage, T eventData)
                    where T : ServiceEventSourceData;

                void Information<T>(int eventId, string eventName, string eventCategoryName, string eventMessage, T eventData)
                    where T : ServiceEventSourceData;

                void Warning<T>(int eventId, string eventName, string eventCategoryName, string eventMessage, T eventData) 
                    where T : ServiceEventSourceData;

                void Error<T>(int eventId, string eventName, string eventCategoryName, string eventMessage, T eventData)
                    where T : ServiceEventSourceData;

                void Critical<T>(int eventId, string eventName, string eventCategoryName, string eventMessage,T eventData)
                    where T : ServiceEventSourceData;
            }
            ```
    * Stateful Service - these services are registered when configuring Stateful Service.
        * [StatefulServiceContext](https://docs.microsoft.com/dotnet/api/system.fabric.statefulservicecontext?view=azure-dotnet)
        * [IStatefulServicePartition](https://docs.microsoft.com/dotnet/api/system.fabric.istatefulservicepartition?view=azure-dotnet)
        * [IReliableStateManager](https://docs.microsoft.com/dotnet/api/microsoft.servicefabric.data.ireliablestatemanager?view=azure-dotnet)
    * Stateless Service - these services are registered when configuring Stateless Service.
        * [StatelessServiceContext](https://docs.microsoft.com/dotnet/api/system.fabric.statelessservicecontext?view=azure-dotnet)
        * [IStatelessServicePartition](https://docs.microsoft.com/dotnet/api/system.fabric.istatelessservicepartition?view=azure-dotnet)
* Listener Level - these service are registered by the infrastructure and are specific to the service replica listener.
    * Base - these services are registered using base classes and instances.
        * IServiceHostListenerInformation
            ``` csharp
            public interface IServiceHostListenerInformation
            {
                string EndpointName { get; }
            }
            ```
    * **aspnetcore** - these listener services are registered when configuring **aspnetcore** listener.
        * IServiceHostAspNetCoreListenerInformation
            ``` csharp
            public interface IServiceHostAspNetCoreListenerInformation : IServiceHostListenerInformation
            {
                string UrlSuffix { get; }
            }
            ```
    * **remoting** - these listener services are registered when configuring **remoting** listener.
        * IServiceHostRemotingListenerInformation
            ``` csharp
            public interface IServiceHostRemotingListenerInformation : IServiceHostListenerInformation
            {
            }
            ```

> **Developer's comment:**
>
> It is important to understand that specific services registrations and service agnostics registrations point to the same instances i.e. `StatefulServiceContext` and `ServiceContext` would point to the same instance.

All build components receive all dependencies registered in the hierarchy where each lower level receives all services from the upper level:

| Name | Level |
| --- | --- |
| Root | 0 |
| Service | 1 |
| Delegates | 2 |
| Listeners | 2 |

## Hierarchical Dependency Injection

Because of it's natural hierarchical structure **CoherentSolutions.Extensions.Hosting.ServiceFabric** supports **hierarchical** dependency injection. 

Let's take a look on the example to understand how it works.

You configure Stateful service and one of the things you need is that all listeners should have registered: `ITransientService`, `IScopedService` and `ISingletonService`. What is more important is that `ISingletonService` should be a real singleton and all endpoints should receive the same instance.

Without hierarchical service registration you have only one choice: configure `ITransientService` and `IScopedService` in each listener and instantiate `ISingletonService` prior to setup but using **CoherentSolutions.Extensions.Hosting.ServiceFabric** this is simple to achieve. 

``` csharp
var singleton = new SingletonService();
new HostBuilder()
    // Point 1: <-- Root Level
    .ConfigureServices( 
        services =>
        {
            services.AddScoped<IScopedService, TransientService>();
            services.AddTransient<ITransientService, TransientService>();
            services.AddSingleton(singleton);
        })
    .DefineStatefulServiceHost(
        serviceBuilder =>
        {
            serviceBuilder
                // Point 2: <-- Service Level
                .ConfigureDependencies(
                    dependencies =>
                    {
                        // dependencies configuration
                    });
                // Point 3: <-- Delegate Level
                .DefineDelegate(
                    delegateBuilder => 
                    {
                        // delegate configuration
                    })
                // Point 4: <-- Listener Level
                .DefineAspNetCoreListener(
                    listenerBuilder =>
                    {
                        // listener configuration
                    })
                // Point 5: <-- Listener Level
                .DefineRemotingListener(
                    listenerBuilder =>
                    {
                        // listener configuration
                    });
            })
    .Build();
```

Here is how it works. 

At `Point 1:` we configure services using native `HostBuilder` method. 

> **Developer's comment**
> 
> These services will be used to create **Root Level** dependency injection container. This dependency injection container is accessible through `IHost.Services`. 

Then at points `Point 1:`, `Point 2:`, `Point 3:` and `Point 4:` there would be separate dependency injection containers configures as:

``` csharp
services.AddScoped<IScopedService, TransientService>();
services.AddTransient<ITransientService, TransientService>();
services.AddSingleton(singleton);
```

... i.e. all services registered on **Root Level** were re-registered on lower level containers.

> **Developer's comment**
> 
> It is important to know that **scoped** and **transient** services are re-registered in the lower dependency injection containers and are resolved using lower level containers while all **singletons** are configured to be resolved using upper level dependency injection container.

What would happen if we would register `ISingletonService` as singleton type?

``` csharp
new HostBuilder()
    .ConfigureServices( 
        services =>
        {
            services.AddScoped<IScopedService, TransientService>();
            services.AddTransient<ITransientService, TransientService>();
            services.AddSingleton<ISingletonService, SingletonService>();
        })
```

The result would be absolutely the same. All lower level dependency injection containers would have configuration similar to:

``` csharp
var singleton = rootContainer.GetRequeredService<ISingletonService>();

services.AddScoped<IScopedService, TransientService>();
services.AddTransient<ITransientService, TransientService>();
services.AddSingleton(singleton);
```

There are two reasons for dependency to be ignored and not promoted to lower level dependency injection container:

1. If lower level dependency injection container already has same registration:

   ``` csharp

    new HostBuilder()
        .ConfigureServices( 
            services =>
            {
                services.AddTransient<ITransientService, RootTransientService>();
            })
        .DefineStatefulServiceHost(
            serviceBuilder =>
            {
                serviceBuilder
                    .ConfigureDependencies(
                        dependencies =>
                        {
                            // All lower level containers would have 
                            // LocalTransientService one instead of RootTransientService
                            services.AddTransient<ITransientService, LocalTransientService>();
                        });
                })
        .Build();

   ```
2. If registration is one of the system types:
    * `IHostedService`

## Using Dependency Injection

### Services Registration

In **CoherentSolutions.Extensions.Hosting.ServiceFabric** services can be registered on any dependency injection level.

* **Root Level**
    ``` csharp
    new HostBuilder()
        .ConfigureServices(
            services => 
            {
                services.AddTransient<IClass, ClassImpl>();
            })
        .Build();
    ```

* **Service Level**
    ``` csharp
    new HostBuilder()
        .DefineStatefulServiceHost(
            serviceBuilder =>
            {
                serviceBuilder
                    .ConfigureDependencies(
                        dependencies => 
                        {
                            dependencies.AddTransient<IClass, ClassImpl>();
                        });
            })
        .Build();
    ```

* **Delegate Level** <a name="delegate-level"></a>
    ``` csharp
    new HostBuilder()
        .DefineStatefulServiceHost(
            serviceBuilder =>
            {
                serviceBuilder
                    .DefineDelegate(
                        delegateBuilder =>
                        {
                            delegateBuilder
                                .ConfigureDependencies(
                                    services =>
                                    {
                                        services.AddTransient<IClass, ClassImpl>();
                                    })
                        });
            })
        .Build();
    ```

* **Listener Level** <a name="listener-level"></a>
    * **aspnetcore** listener:
        * Startup.ConfigureServices(...)
        * IWebHostBuilder.ConfigureServices(...)
            ``` csharp
            new HostBuilder()
                .DefineStatefulServiceHost(
                    serviceBuilder =>
                    {
                        serviceBuilder
                            .DefineAspNetCoreListener(
                                listenerBuilder =>
                                {
                                    listenerBuilder
                                        .ConfigureWebHost(
                                            webHostBuilder =>
                                            {
                                                webHostBuilder.ConfigureServices(
                                                    services => 
                                                    {
                                                        services.AddTransient<IClass, ClassImpl>();
                                                    });
                                            });
                                });
                    })
                .Build();
            ```
        > **Developer's comment**
        > 
        > This methods are absolutely the same as default services registration flow in **aspnetcore** application.
    * **remoting** listener:
        ``` csharp
        new HostBuilder()
            .DefineStatefulServiceHost(
                serviceBuilder =>
                {
                    serviceBuilder
                        .DefineRemotingListener(
                            listenerBuilder =>
                            {
                                listenerBuilder
                                    .ConfigureDependencies(
                                        services =>
                                        {
                                            services.AddTransient<IClass, ClassImpl>();
                                        })
                            });
                })
            .Build();
        ```
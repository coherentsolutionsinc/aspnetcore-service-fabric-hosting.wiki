# Organization

All _building blocks_ are organized in the hierarchy with dependency injection levels where lower level receives all services available on the higher level.

* **host** (via `HostBuilder`) - is a root level
    * **service** (via `serviceBuilder`) - service level
        * **delegate** (via `delegateBuilder`) - delegate level
        * **listener** (via `listenerBuilder`) - listener level

This basically means that we can use any service defined on service level within the delegate. This is called **Hierarchical Services Registration**.

Imagine the following example.

You have a `StatefulService` with one `Delegate`, `AspNetCoreListener` and `RemotingListener`. All of them should use shared singleton instance of the `ISingletonService`and have the same implementations for two more services: `IScopedService` and `ITransientService`.

Here the how it can be implemented without help of the infrastructure.

``` csharp
// Example: Implementing use case by registering all dependencies on each level.

var singleton = new SingletonService();
new HostBuilder()
    .ConfigureServices( 
        services =>
        {
            services.AddScoped<IScopedService, ScopedService>();
            services.AddTransient<ITransientService, TransientService>();
            services.AddSingleton(singleton);
        })
    .DefineStatefulServiceHost(
        serviceBuilder =>
        {
            serviceBuilder
                .DefineDelegate(
                    delegateBuilder => 
                    {
                        delegateBuilder.ConfigureDependencies(
                            dependencies =>
                            {
                                dependencies.AddScoped<IScopedService, ScopedService>();
                                dependencies.AddTransient<ITransientService, TransientService>();
                                dependencies.AddSingleton(singleton);
                            });
                    })
                .DefineAspNetCoreListener(
                    listenerBuilder =>
                    {
                        listenerBuilder.ConfigureWebHost(
                            webHostBuilder =>
                            {
                                webHostBuilder.ConfigureServices(
                                    services => 
                                    {
                                        services.AddScoped<IScopedService, ScopedService>();
                                        services.AddTransient<ITransientService, TransientService>();
                                        services.AddSingleton(singleton);
                                    })
                            });
                    })
                .DefineRemotingListener(
                    listenerBuilder =>
                    {
                        listenerBuilder.ConfigureDependencies(
                            dependencies =>
                            {
                                dependencies.AddScoped<IScopedService, ScopedService>();
                                dependencies.AddTransient<ITransientService, TransientService>();
                                dependencies.AddSingleton(singleton);
                            });
                    });
        })
    .Build();
```

This would work unless implementation of `ISingletonService` is for example depends on the `IConfiguration` configured assembled by `HostBuilder`. In this case we aren't able to create instance of `ISingletonService` in advance.

Here is how it can be implemented with the help of the infrastructure.

``` csharp
// Example: Implementing use case by allowing infrastructure to expose
//          hierarchy services registration.

new HostBuilder()
    .ConfigureServices( 
        services =>
        {
            services.AddScoped<IScopedService, ScopedService>();
            services.AddTransient<ITransientService, TransientService>();
            services.AddSingleton<ISingletonService, SingletonService>();
        })
    .DefineStatefulServiceHost(
        serviceBuilder =>
        {
            serviceBuilder
                .DefineDelegate(delegateBuilder => { ... })
                .DefineAspNetCoreListener(listenerBuilder => { ... })
                .DefineRemotingListener(listenerBuilder => { ... });
        })
    .Build();
```

There is one very important points to understand: 

1. Each _building block_ has it's own dependency injection container. The singleton services are **proxied** while scoped and transient services are **re-registered**. 
2. The service registration isn't flowed when:
    * Lower level dependency injection container already has the same service type registration.

        ``` csharp
        // Example: Overridding service registered on the root level with different 
        //          implementation on service level.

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
                                // All lower level building block will now have 
                                // LocalTransientService implementation instead of RootTransientService.
                                services.AddTransient<ITransientService, LocalTransientService>();
                            });
                    })
            .Build();
        ```
    * Service registration is done for one of the system types: `IHostedService` etc.

# Built-in services

There are multiple services registered automatically by the infrastructure on all hierarchy levels.

## Root level

These services are registered automatically by `HostBuilder` on root level.

* [IConfiguration](https://docs.microsoft.com/en-us/dotnet/api/microsoft.extensions.configuration.iconfiguration?view=aspnetcore-2.1)
* [IHostingEnvironment](https://docs.microsoft.com/en-us/dotnet/api/microsoft.extensions.hosting.ihostingenvironment?view=aspnetcore-2.1)

## Service level

These services are registered automatically by the infrastructure on service level. 

**Common**

These service are common to both **stateful service** and **stateless service**.

* `IServiceEventSource`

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

**Stateful Service**

These services are specific to **stateful service**

* [StatefulServiceContext](https://docs.microsoft.com/dotnet/api/system.fabric.statefulservicecontext?view=azure-dotnet) also available as `ServiceContext`.
* [IStatefulServicePartition](https://docs.microsoft.com/dotnet/api/system.fabric.istatefulservicepartition?view=azure-dotnet) also available as `IServicePartition`.
* [IReliableStateManager](https://docs.microsoft.com/dotnet/api/microsoft.servicefabric.data.ireliablestatemanager?view=azure-dotnet)

**Stateless Service**

These services are specific to **stateless service**

* [StatelessServiceContext](https://docs.microsoft.com/dotnet/api/system.fabric.statelessservicecontext?view=azure-dotnet) also available as `ServiceContext`.
* [IStatelessServicePartition](https://docs.microsoft.com/dotnet/api/system.fabric.istatelessservicepartition?view=azure-dotnet) also available as `IServicePartition`.

## Delegate level

These services are registered automatically by the infrastructure on delegate level. 

**Stateful Service**

These services are specific to **stateful service**

* `IStatefulServiceDelegateInvocationContext`

    ``` csharp
    public interface IStatefulServiceDelegateInvocationContext
    {
        StatefulServiceLifecycleEvent Event { get; }
    }
    ```

**Stateless Service**

These services are specific to **stateless service**
* `IStatelessServiceDelegateInvocationContext`

    ``` csharp
    public interface IStatelessServiceDelegateInvocationContext
    {
        StatelessServiceLifecycleEvent Event { get; }
    }
    ```

## Listener level

These services are registered automatically by the infrastructure on listener level. 

**AspNetCoreListener**

These services are specific to **aspnetcore listener**. 

* `IServiceHostAspNetCoreListenerInformation` also available as `IServiceHostListenerInformation`

    ``` csharp
    public interface IServiceHostListenerInformation
    {
        string EndpointName { get; }
    }

    public interface IServiceHostAspNetCoreListenerInformation : IServiceHostListenerInformation
    {
        // The URL suffix set by Service Fabric middleware 
        // when setting UseUniqueServiceUrlIntegration() is on.
        string UrlSuffix { get; }
    }
    ```

**RemotingListener**

These services are specific to **remoting listener**

* `IServiceHostRemotingListenerInformation` also available as `IServiceHostListenerInformation`

    ``` csharp
    public interface IServiceHostListenerInformation
    {
        string EndpointName { get; }
    }

    public interface IServiceHostRemotingListenerInformation : IServiceHostListenerInformation
    {
    }
    ```
## Hierarchical Dependencies Registration

All service components are organized in the hierarchy with dependency injection levels where lower level receives all dependency registrations done on the higher level (except ones that were explicitly overridden on lower level).

* **host** - all dependencies registered on `HostBuilder`.
    * **service** - all dependencies registered inside `DefineStatefulService(...)` or `DefineStatelessService(...)` method.
        * **event source** - all dependencies registered inside `SetupEventSource(...)` method.
        * **delegate** - all dependencies registered inside `DefineDelegate(...)` method.
        * **listener** - all dependencies registered inside `DefileAspNetCoreListener(...)` or `DefineRemotingListener(...)` method.

This hierarchy allows us to register a dependency on **host** level and consume it on **delegate** level. This is called **Hierarchical Dependencies Registration**.

Imagine the following example.

You want to create a stateful service with two endpoints (ASP.NET Core and Remoting) and configure and background job. All these components should have access to shared singleton instance of the `ISingletonService` and have a separate instances of `IScopedService` and `ITransientService`.

Here is how it can be implemented manually.

``` csharp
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

This works unless implementation of `ISingletonService` has dependencies. Imaging that is depends on the `IConfiguration` configured by `HostBuilder`. In this case we aren't able to create instance of `ISingletonService` in advance.

Let's see how both of these cases can be implemented using hierarchy dependencies registration.

``` csharp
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

That's it.

The important points about hierarchical dependencies registration are:

1. All components have own dependency injection container. The singleton services are **proxied** while scoped and transient services are **re-registered**. 
2. Dependency registration isn't proxied or re-registered if the same dependency is registered on the lower level:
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
                            // All lower levels will now have  LocalTransientService 
                            // implementation instead of RootTransientService.
                            services.AddTransient<ITransientService, LocalTransientService>();
                        });
                })
        .Build();
    ```
3. The dependencies of the following types aren't proxied or re-registered:
    * `IHostedService`

## Built-in dependencies

There are multiple dependencies registered automatically by the infrastructure on all hierarchy levels.

### Host

* [IConfiguration](https://docs.microsoft.com/en-us/dotnet/api/microsoft.extensions.configuration.iconfiguration?view=aspnetcore-2.1)
* [IHostingEnvironment](https://docs.microsoft.com/en-us/dotnet/api/microsoft.extensions.hosting.ihostingenvironment?view=aspnetcore-2.1)

### Service

These dependencies are accessible in both stateful and stateless services:

* [ServiceContext](https://docs.microsoft.com/en-us/dotnet/api/system.fabric.servicecontext?view=azure-dotnet)
* [IServicePartition](https://docs.microsoft.com/en-us/dotnet/api/system.fabric.iservicepartition?view=azure-dotnet)

These dependencies are specific to stateful service:

* [StatefulServiceContext](https://docs.microsoft.com/dotnet/api/system.fabric.statefulservicecontext?view=azure-dotnet) same instance as `ServiceContext`.
* [IStatefulServicePartition](https://docs.microsoft.com/dotnet/api/system.fabric.istatefulservicepartition?view=azure-dotnet) same instance as `IServicePartition`.
* [IReliableStateManager](https://docs.microsoft.com/dotnet/api/microsoft.servicefabric.data.ireliablestatemanager?view=azure-dotnet)

These dependencies are specific to stateless service:

* [StatelessServiceContext](https://docs.microsoft.com/dotnet/api/system.fabric.statelessservicecontext?view=azure-dotnet) same instance as `ServiceContext`.
* [IStatelessServicePartition](https://docs.microsoft.com/dotnet/api/system.fabric.istatelessservicepartition?view=azure-dotnet) same instance as `IServicePartition`.

### Event Source

There is no special built-in dependencies registered for event source.

### Delegate

These dependencies are accessible in both stateful and stateless services:

* `IServiceEventSource` (and all [specialized interfaces](https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/Configuring-Services#Specialized-Interfaces))

    ``` csharp
    public interface IServiceEventSource
    {
        void WriteEvent<T>(
            ref T eventData)
            where T : ServiceEventSourceData;
    }
    ```

These dependencies are specific to stateful service:

* `IStatefulServiceDelegateInvocationContext`

    ``` csharp
    public interface IStatefulServiceDelegateInvocationContext
    {
        StatefulServiceLifecycleEvent Event { get; }
    }
    ```

These dependencies are specific to stateless service:

* `IStatelessServiceDelegateInvocationContext`

    ``` csharp
    public interface IStatelessServiceDelegateInvocationContext
    {
        StatelessServiceLifecycleEvent Event { get; }
    }
    ```

### Listener

These dependencies are accessible in both ASP.NET Core and Remoting listeners:

* `IServiceEventSource` (and all [specialized interfaces](https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/Configuring-Services#Specialized-Interfaces))

    ``` csharp
    public interface IServiceEventSource
    {
        void WriteEvent<T>(
            ref T eventData)
            where T : ServiceEventSourceData;
    }
    ```
* `IServiceHostListenerInformation`

    ``` csharp
    public interface IServiceHostListenerInformation
    {
        string EndpointName { get; }
    }
    ```

These services are specific to ASP.NET Core endpoints:

* `IServiceHostAspNetCoreListenerInformation`

    ``` csharp
    public interface IServiceHostAspNetCoreListenerInformation : IServiceHostListenerInformation
    {
        // The URL suffix set by Service Fabric middleware 
        // when setting UseUniqueServiceUrlIntegration() is on.
        string UrlSuffix { get; }
    }
    ```

These services are specific to Remoting listeners:

* `IServiceHostRemotingListenerInformation`

    ``` csharp
    public interface IServiceHostRemotingListenerInformation : IServiceHostListenerInformation
    {
    }
    ```
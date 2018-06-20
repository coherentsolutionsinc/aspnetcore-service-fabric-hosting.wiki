## Automatic Services Registration

When configuring Stateful or Stateless service **CoherentSolutions.Extensions.Hosting.ServiceFabric** automatically manages to register services of the following categories:

* Default - these services are registered by `HostBuilder` and inside the `HostBuilder.ConfigureServices(...)` methods.
    * [IConfiguration][8]
    * [IHostingEnvironment][9]
        > **Developer's comment:**
        >
        > It is important to understand that for **aspnetcore** listeners there would be two different registrations of `IHostingEnvironment`: 
        > * `Microsoft.Extensions.Hosting.IHostingEnvironment` from `HostBuilder` 
        > * `Microsoft.AspNetCore.Hosting.IHostingEnvironment` from `WebHostBuilder` 
        >
        > For **remoting** listener only `Microsoft.Extensions.Hosting.IHostingEnvironment` gets registered.
    * More... Please see [HostBuilder][10] documentation
* Service Agnostic - these services are registered using base classes and instances and can be consumed by specifying base type i.e. `ServiceContext` instead of `StatefulServiceContext`.
    * [ServiceContext][1]
    * [IServicePartition][2]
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
    * IServiceHostListenerInformation
        ``` csharp
        public interface IServiceHostListenerInformation
        {
            string EndpointName { get; }
        }
        ```
* Stateful Service - these services are registered when configuring Stateful Service.
    * [StatefulServiceContext][3]
    * [IStatefulServicePartition][4]
    * [IReliableStateManager][5]
* Stateless Service - these services are registered when configuring Stateless Service.
    * [StatelessServiceContext][6]
    * [IStatelessServicePartition][7]

There are also specific services registrations done on the listener type basis:
* **aspnetcore** listener:
    * IServiceHostAspNetCoreListenerInformation
        ``` csharp
        public interface IServiceHostAspNetCoreListenerInformation : IServiceHostListenerInformation
        {
            string UrlSuffix { get; }
        }
        ```
* **remoting** listener:
    * IServiceHostRemotingListenerInformation
        ``` csharp
        public interface IServiceHostRemotingListenerInformation : IServiceHostListenerInformation
        {
        }
        ```

> **Developer's comment:**
>
> It is important to understand that specific services registrations and service agnostics registrations can point to the same instances i.e. `StatefulServiceContext` and `ServiceContext` would point to the same instance.

## Custom Services Registration

Custom services registration can be performed on **host**, **service**, **delegate** and **listeners** levels. Please see [here][11] for details about services registration hierarchy.

* **host**
    ``` csharp
    new HostBuilder()
        .ConfigureServices(
            services => 
            {
                services.AddTransient<IClass, ClassImpl>();
            })
        .Build();
    ```

* **service**
    ``` csharp
    new HostBuilder()
        .ConfigureStatefulServiceHost(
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

* **delegate**
    ``` csharp
    new HostBuilder()
        .ConfigureStatefulServiceHost(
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

* **aspnetcore** listener:
    * Startup.ConfigureServices(...)
    * IWebHostBuilder.ConfigureServices(...)
        ``` csharp
        new HostBuilder()
            .ConfigureStatefulServiceHost(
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
    * ListenerBuilder.ConfigureDependencies(...)
        ``` csharp
        new HostBuilder()
            .ConfigureStatefulServiceHost(
                serviceBuilder =>
                {
                    serviceBuilder
                        .DefineAspNetCoreListener(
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
    All these methods are equal.
* **remoting** listener:
    * ListenerBuilder.ConfigureDependencies(...)
        ``` csharp
        new HostBuilder()
            .ConfigureStatefulServiceHost(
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

All services registered on listener basis are local to listener and aren't shared between listeners.

[1]:  https://docs.microsoft.com/en-us/dotnet/api/system.fabric.servicecontext?view=azure-dotnet "docs.microsoft.com: ServiceContext"
[2]:  https://docs.microsoft.com/en-us/dotnet/api/system.fabric.iservicepartition?view=azure-dotnet "docs.microsoft.com: IServicePartition"
[3]:  https://docs.microsoft.com/dotnet/api/system.fabric.statefulservicecontext?view=azure-dotnet "docs.microsoft.com: StatefulServiceContext"
[4]:  https://docs.microsoft.com/dotnet/api/system.fabric.istatefulservicepartition?view=azure-dotnet "docs.microsoft.com: IStatefulServicePartition"
[5]:  https://docs.microsoft.com/dotnet/api/microsoft.servicefabric.data.ireliablestatemanager?view=azure-dotnet "docs.microsoft.com: IReliableStateManager"
[6]:  https://docs.microsoft.com/dotnet/api/system.fabric.statelessservicecontext?view=azure-dotnet "docs.microsoft.com: StatelessServiceContext"
[7]:  https://docs.microsoft.com/dotnet/api/system.fabric.istatelessservicepartition?view=azure-dotnet "docs.microsoft.com: IStatelessServicePartition"
[8]:  https://docs.microsoft.com/en-us/dotnet/api/microsoft.extensions.configuration.iconfiguration?view=aspnetcore-2.1 "docs.microsoft.com: IConfiguration"
[9]:  https://docs.microsoft.com/en-us/dotnet/api/microsoft.extensions.hosting.ihostingenvironment?view=aspnetcore-2.1 "docs.microsoft.com: IHostingEnvironment"
[10]: https://docs.microsoft.com/en-us/aspnet/core/fundamentals/host/generic-host?view=aspnetcore-2.1
[11]: https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/Hierarchical-Services-Registration "Hierarchical Services Registration"

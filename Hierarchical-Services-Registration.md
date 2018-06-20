**CoherentSolutions.Extensions.Hosting.ServiceFabric** supports **hierarchical** services registration flow. 

Let's take a look on the example to understand how it works.

You configure Stateful service and one of the things you need is that all listeners should have registered: `ITransientService`, `IScopedService` and `ISingletonService`. What is more important is that `ISingletonService` should be a real singleton and all endpoints should receive the same instance.

Without hierarchical service registration you have only one choice: configure `ITransientService` and `IScopedService` in each listener and instantiate `ISingletonService` prior building the host.

``` csharp
var singleton = new SingletonService();
new HostBuilder()
    // Point 1:
    .ConfigureServices( 
        services =>
        {
            services.AddScoped<IScopedService, TransientService>();
            services.AddTransient<ITransientService, TransientService>();
            services.AddSingleton(singleton);
        })
    .ConfigureStatefulServiceHost(
        serviceBuilder =>
        {
            serviceBuilder
                // Point 2:
                .DefineDelegate(
                    delegateBuilder => 
                    {
                        // delegate configuration
                    })
                // Point 3:
                .DefineAspNetCoreListener(
                    listenerBuilder =>
                    {
                        // listener configuration
                    })
                // Point 4:
                .DefineRemotingListener(
                    listenerBuilder =>
                    {
                        // listener configuration
                    });
            })
    .Build();
```

At `Point 1:` we configure services using native `HostBuilder` method. These services will be used to create root DI container with dedicated `IServiceProvider`. This `IServiceProvider` can be accessed as `IHost.Services`. The interesting part here is that at each point `Point 2:`, `Point 3:` and `Point 4:` there would be a separate DI container and each of it would have configuration equivalent to:

``` csharp
services.AddScoped<IScopedService, TransientService>();
services.AddTransient<ITransientService, TransientService>();
services.AddSingleton(singleton);
```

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

The result will be obsoletely the same. `Point *:` this configuration is equivalent to:

``` csharp
var singleton = baseProvider.GetRequeredService<ISingletonService>();

services.AddScoped<IScopedService, TransientService>();
services.AddTransient<ITransientService, TransientService>();
services.AddSingleton(singleton);
```

It is important to know that **scoped** and **transient** services are re-registered in the lower DI containers _(and would be resolved using container services)_ but all **singletons** are resolved in advance using defined DI container.

In addition **CoherentSolutions.Extensions.Hosting.ServiceFabric** provides additional level services registration at `Point 1.5:`. The mechanics here is absolutely the same as in the above example. This happen because in the above example we still have `Point 1.5:` and its DI container but it is hidden from the configuration point of view.

``` csharp
var singleton = new SingletonService();
new HostBuilder()
    // Point 1:
    .ConfigureServices( 
        services =>
        {
        })
    .ConfigureStatefulServiceHost(
        serviceBuilder =>
        {
            serviceBuilder
                // Point 1.5:
                .ConfigureDependencies(
                    dependencies =>
                    {
                        services.AddScoped<IScopedService, TransientService>();
                        services.AddTransient<ITransientService, TransientService>();
                        services.AddSingleton(singleton);
                    });
                // Point 2:
                .DefineDelegate(
                    delegateBuilder => 
                    {
                        // delegate configuration
                    })
                // Point 3:
                .DefineAspNetCoreListener(
                    listenerBuilder =>
                    {
                        // listener configuration
                    })
                // Point 4:
                .DefineRemotingListener(
                    listenerBuilder =>
                    {
                        // listener configuration
                    });
            })
    .Build();
```

> **Developer's comment**
> 
> There are several types of services that aren't propagated to lower DI containers:
> * No `IHostedService` services registered in `ConfigureServices(...)` aka **Point 1** are propagated to the lower DI containers.
> * No open-generic singletons are kept as singletons. They would be instantiated separately in each of DI containers.
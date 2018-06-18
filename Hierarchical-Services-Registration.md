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
                .DefineAspNetCoreListener(
                    listenerBuilder =>
                    {
                        // listener configuration
                    })
                // Point 3:
                .DefineRemotingListener(
                    listenerBuilder =>
                    {
                        // listener configuration
                    });
            })
    .Build();
```

At `Point 1:` we configure services using native `HostBuilder` mechanism. These services would make the DI container and therefore dedicated `IServiceProvider` that would be accessible from `IHost.Services`. The interesting thing here is that at `Point 2:` and `Point 3:` there would be two additional DI containers each of it would have configuration equivalent to:

``` csharp
services.AddScoped<IScopedService, TransientService>();
services.AddTransient<ITransientService, TransientService>();
services.AddSingleton(singleton);
```

What would happen if we would have different configuration?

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

The result will be obsoletely the same. For `Point 2:` and `Point 3:` this configuration is equivalent to:
``` csharp
var singleton = baseProvider.GetRequeredService<ISingletonService>();

services.AddScoped<IScopedService, TransientService>();
services.AddTransient<ITransientService, TransientService>();
services.AddSingleton(singleton);
```

The important thing to note is that while **scoped** and **transient** registration are re-registered in the lower DI containers all **singletons** are resolved within own DI container.

In addition **CoherentSolutions.Extensions.Hosting.ServiceFabric** provides additional level of DI container at `Point 1.5:`. The mechanics here is absolutely the same as is was in the above example: at `Point 1.5:` there would be additional DI container creates with **scoped** and **transient** registrations re-registered and **singletons** resolved within own DI container. 

The listeners in turn will now consume `Point 1.5:` DI container.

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
                .DefineAspNetCoreListener(
                    listenerBuilder =>
                    {
                        // listener configuration
                    })
                // Point 3:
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
> There are several types of services that aren't promoted:
> * No `IHostedService` services registered in `ConfigureServices(...)` aka **Point 1** are propagated to the lower DI containers.
> * No open-generic singletons are kept as singletons. They would be instantiated separately in each of DI containers.
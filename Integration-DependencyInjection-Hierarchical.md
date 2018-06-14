Sometime when configuring Reliable Service there can be a need to have services registered for all listeners. `HybridHostBuilder` supports **hierarchical** services registration.

**Example**

You configure Stateful service and one of the things you need is that all listeners should have registered: `ITransientService`, `IScopedService` and `ISingletonService`. What is more important is that `ISingletonService` should be a real singleton and all endpoints should receive the same instance.

Without hierarchical service registration you have only one choice: configure `ITransientService` and `IScopedService` in each listener and instantiate `ISingletonService` prior building the host.

``` csharp
var singleton = new SingletonService();
new HybridHostBuilder()
    .ConfigureStatefulServiceHost(
        serviceHostBuilder =>
        {
            serviceHostBuilder
                .DefineAspNetCoreListener(
                    listenerBuilder =>
                    {
                        listenerBuilder
                            .ConfigureDependencies(
                                services =>
                                {
                                    services.AddTransient<ITransientService, TransientService>();
                                    services.AddScoped<IScopedService, TransientService>();
                                    services.AddSingleton<ISingletonService>(singleton);
                                });
                    })
                .DefineRemotingListener(
                    listenerBuilder =>
                    {
                        listenerBuilder
                            .ConfigureDependencies(
                                services =>
                                {
                                    services.AddTransient<ITransientService, TransientService>();
                                    services.AddScoped<IScopedService, TransientService>();
                                    services.AddSingleton<ISingletonService>(singleton);
                                });
                    });
            })
    .Build();
```

In case creation of `SingletonService` requires complex logic and multiple services then all of that should be implemented by hand.

Now if we would use hierarchical service registration.

``` csharp
new HybridHostBuilder()
    .ConfigureStatefulServiceHost(
        serviceHostBuilder =>
        {
            serviceHostBuilder
                .ConfigureDependencies(
                    services =>
                    {
                        // Registration of Transient and Scoped would be propagate to child containers.
                        services.AddTransient<ITransientService, TransientService>();
                        services.AddScoped<IScopedService, TransientService>();

                        // The singleton instance would be created on first requests from the 
                        // services registered in shared container i.e. in this method call.
                        services.AddSingleton<ISingletonService, SingletonService>();
                    })
                .DefineAspNetCoreListener(
                    listenerBuilder =>
                    {
                        // Setup code
                    })
                .DefineRemotingListener(
                    listenerBuilder =>
                    {
                        // Setup code
                    });
            })
    .Build();
```


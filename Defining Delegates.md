**delegate** building block represents a job to execute in a certain moment of service life time. It is defined using `DefineDelegate(...)` method that accepts a delegate used to setup delegate using `delegateBuilder`.

``` csharp
new HostBuilder()
    .DefineStatefulService(
        serviceBuilder => 
        { 
            serviceBuilder.DefineDelegate(delegateBuilder => { ... });
        })
    .Build()
    .Run()
```

The `delegateBuilder` is implements various methods for setting up a delegate's execution. 

* `UseDelegate(...)` is used to set delegate to execute.
    ``` csharp
    ...

    .DefineDelegate(
        delegateBuilder => 
        {
            delegateBuilder.UseDelegate(() => { ... }));
        })
    
    ...
    ``` 
    
    `UseDelegate(...)` can accept any synchronous delegate i.e. `Action<...>` or asynchronous delegate `Func<..., Task>` with up to fifteen arguments (all delegates with return type different from `Task` are considered synchronous). 
    
    Asynchronous delegates can require caller's cancellation token to be able to react on caller's state. Caller's cancellation token can be obtainer by including `CancellationToken` arguments.

    ``` csharp
    ...

    .DefineDelegate(
        delegateBuilder =>
        {
            delegateBuilder.UseDelegate((CancellationToken cancellationToken) => Task.Delay(Timeout.Infinite, cancellationToken));
        }
    )

    ...
    ```

    When `Action` or `Func` have parameters dependency injection is used to fullfil invocation parameters. 

    ``` csharp
    ...

    delegateBuilder.UseDelegate((ServiceContext context, ICustomService service) => { ... })
   
    ...
    ```

    In this example `ServiceContext` and `ICustomService` will be resolved through [Delegate Level](https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/Understanding-Dependency-Injection#delegate-level) dependency injection container.
    
> **Developer's comment:**
>
> Currently only **service** building block supports delegates and these delegates are executed in `RunAsync(...)` method after all listeners are opened.
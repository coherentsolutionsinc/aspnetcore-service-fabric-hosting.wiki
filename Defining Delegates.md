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

> **Developer's comment:**
>
> Currently only **service** building block supports delegates and these delegates are executed in `RunAsync(...)` method after all listeners are opened.
In **CoherentSolutions.Extensions.Hosting.ServiceFabric** delegate represents a job to execute in a certain moment of time.

> **Developer's comment:**
>
> Currently only **service** building block supports delegates and these delegates are executed in `RunAsync(...)` method.

Configuration of **delegate** is done using `delegateBuilder` accessible in configuration action.

Here is the list of available methods:

* `UseDelegate(...)` is used to set delegate to execute.
    ``` csharp
    ...

    .DefineDelegate(
        delegateBuilder => 
        {
            delegateBuilder.UseDelegate(() => { /* code */ }));
        })
    
    ...
    ``` 
    > `UseDelegate(...)` can accept any synchronous delegate i.e. `Action<...>` or asynchronous delegate `Func<..., Task>` with up to fifteen arguments. All delegate's arguments are resolved using DI container with the exception for `CancellationToken`. `CancellationToken` can be acquired by adding it to the argument list.

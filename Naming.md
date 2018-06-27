All _building blocks_ of **CoherentSolutions.Extensions.Hosting.ServiceFabric** share the same naming convention to express configuration methods behavior.

## Use*(...) Methods

`Use(...)` methods allow to set custom values to be used by a `builder`. 

Multiple invocations **don't** stack - only the last invocation counts.

``` csharp
...

.DefineAspNetCoreListener(
    listenerBuilder =>
    {
        listenerBuilder
            .UseWebHostBuilder(() => CreateBuilderA())
            .UseWebHostBuilder(() => CreateBuilderB()) // <-- This is the final value
    });

...
```
## Configure*(...) Methods

`Configure(...)` methods allow to enqueue a configuration delegate into `builder's` pipeline. 

Multiple invocations **do** stack and are executed in order defined.

``` csharp
...

.DefineAspNetCoreListener(
    listenerBuilder =>
    {
        listenerBuilder
            .ConfigureWebHost(builder => /* code1 */)
            .ConfigureWebHost(builder => /* code2 */)
    });

...
```

Is equivalent to 

``` csharp
...

.DefineAspNetCoreListener(
    listenerBuilder =>
    {
        listenerBuilder
            .ConfigureWebHost(
                builder =>
                { 
                    /* code1 */
                    /* code2 */
                })
    });

...
```

## Define*(...) Methods

`Define(...)` methods allow to define a new building block. 

Multiple invocations **count**. Each `Define()` create new building block.

``` csharp
...

new HostBuilder()
    .DefineStatelessServiceHost(
        serviceBuilder =>
        {
            serviceBuilder
                .DefineAspNetCoreListener( // <-- Create new listener for 'endpoint1'
                    listenerBuilder =>
                    {
                        listenerBuilder.UseEndpointName("endpoint1");
                    })
                .DefineAspNetCoreListener( // <-- Create new listener for 'endpoint2'
                    listenerBuilder =>
                    {
                        listenerBuilder.UseEndpointName("endpoint2");
                    });
            //   ^ 
            //   | 
            // Now there are two listeners in total.
        })

...
```
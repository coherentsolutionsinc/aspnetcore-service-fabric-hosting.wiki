All _block builders_ in **CoherentSolutions.Extensions.Hosting.ServiceFabric** project share the naming convention to express configuration methods behavior.

## Use*(...) methods

This family of methods is used to **set** custom values to be used by _block builder_. All subsequent calls **override** previously set value. 

``` csharp
// Example: Set custom WebHostBuilder factory function to be used
//          by **aspnetcore listener** when creating WebHostBuilder instance.

...

.DefineAspNetCoreListener(
    listenerBuilder =>
    {
        listenerBuilder
            .UseWebHostBuilder(() => { ... }) // <-- this value is overriden by next call.
            .UseWebHostBuilder(() => { ... })
    });

...
```

## Configure*(...) Methods

This family of methods is used to enqueue enqueue configuration action into _builder's_ pipeline. All calls **do** stack.

``` csharp
// Example: Configure two actions to be called to configure WebHostBuilder.

...

.DefineAspNetCoreListener(
    listenerBuilder =>
    {
        listenerBuilder
            .ConfigureWebHost(builder => { ... }) // <-- this action will be called first
            .ConfigureWebHost(builder => { ... }) // <-- this action will be called second
    });

// The equivalent configuration can be achieved using single
// call to ConfigureWebHost.

.DefineAspNetCoreListener(
    listenerBuilder =>
    {
        listenerBuilder
            .ConfigureWebHost(builder => 
                { 
                    ... // <-- the first block of code 
                    ... // <-- the second block of code
                })
    });

...
```

## Define*(...) Methods

This family of methods is used to define new _building blocks_. Every call creates **new** _building block_.

``` csharp
// Example: Defining two aspnetcore listeners.

...

new HostBuilder()
    .DefineStatelessServiceHost(
        serviceBuilder =>
        {
            serviceBuilder
                .DefineAspNetCoreListener( // <-- Create new listener for 'endpoint1'
                    listenerBuilder => { ... })
                .DefineAspNetCoreListener( // <-- Create new listener for 'endpoint2'
                    listenerBuilder => { ... });
        })

...
```
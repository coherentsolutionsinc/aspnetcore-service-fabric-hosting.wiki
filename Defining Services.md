## Contents

* [Defining Service](https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/Defining-Services#defining-service)
* [Defining Services](https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/Defining-Services#defining-services)

## Defining Service

**service** building block is the one that all services configuration starts from. It is defined using `DefineStatefulService(...)` or `DefineStatelessService(...)` methods. No matter what kind of service do you setup both of these methods accept a delegate used to setup service using `serviceBuilder`.

``` csharp
new HostBuilder()
    .DefineStatefulService(serviceBuilder => { ... })
    .Build()
    .Run()
```

The `serviceBuilder` is implements various methods for setting up a service. In another words `serviceBuilder` represents a base building blocks and acts as a container for every _artifact_ configured by _leaf building blocks_.

* `UseServiceType(...)` is used to set service type name. This name is defined in `ServiceManifest.xml`
    ``` csharp
    ...

    .DefineStatefulService(
        serviceBuilder => 
        {
            serviceBuilder.UseServiceType("StatefulServiceType");
        })

    ...
    ```

* `DefineDelegate(...)` is used to define a new **delegate** building block.
    ``` csharp
    ...

    .DefineStatefulService(
        serviceBuilder => 
        {
            serviceBuilder.DefineDelegate(delegateBuilder => { ... });
        })

    ...
    ```

* `DefineAspNetCoreListener(...)` is used to define a new **aspnetcore listener** building block.
    ``` csharp
    ...

    .DefineStatefulService(
        serviceBuilder => 
        {
            serviceBuilder.DefineAspNetCoreListener(aspNetListenerBuilder => { ... });
        })

    ...
    ``` 

* `DefineRemotingListener(...)` is used to define a new **remoting listener** building block.
    ``` csharp
    ...

    .DefineStatefulService(
        serviceBuilder => 
        {
            serviceBuilder.DefineRemotingListener(remotingListenerBuilder => { ... });
        })

    ...
    ``` 
## Defining Services

Multiple calls to `DefineStatefulService(...)` or `DefineStatelessService(...)` results in a multiple **service** building blocks being registered for executing in `HostBuilder`. This allows to setup more that one service in single entry point.

``` csharp
new HostBuilder()
    .DefineStatefulService(serviceBuilder => { ... })
    .DefineStatelessService(serviceBuilder => { ... })
    .Build()
    .Run()
```

> **Developer's comment:**
>
> When configuring multiple services and these services use [shared process](https://docs.microsoft.com/en-us/azure/service-fabric/service-fabric-hosting-model) hosting model then all `static` variables are shared between services.
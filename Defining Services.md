Service (or **service** building block) represents a configuration of [reliable service](https://docs.microsoft.com/en-us/azure/service-fabric/service-fabric-reliable-services-introduction). How services is defined depends on the service type - it is `DefineStatefulService(...)` for **stateful service** and `DefineStatelessService(...)` for **stateless service**.

``` csharp
// Example: Defining stateful service.

new HostBuilder()
    .DefineStatefulService(serviceBuilder => { ... })
    .Build()
    .Run()
```

You can define multiple services inside single `CodePackage` by simply calling `DefineStatefulService(...)` and `DefineStatelessService(...)` methods multiple times.

**ServiceManifest.xml**

``` xml
<!-- Example: ServiceManifest.xml with multiple service types-->

<ServiceManifest Name="ServicePkg" Version="1.0.0">
    <ServiceTypes>
        <StatefulServiceType ... />
        <StatelessServiceType ... />
    </ServiceTypes>
</ServiceManifest>
```

**Program.cs**

``` csharp
// Example: Defining stateful and stateless services.
//
// **WARNING**: When configuring multiple services within the same assembly 
//              and these services use shared process hosting model then 
//              all statics are shared between services.
//
//              More information about shared hostring process model can be found here:
//              https://docs.microsoft.com/en-us/azure/service-fabric/service-fabric-hosting-model

new HostBuilder()
    .DefineStatefulService(serviceBuilder => { ... })
    .DefineStatelessService(serviceBuilder => { ... })
    .Build()
    .Run()
```

Service configuration is done using `serviceBuilder`. This `serviceBuilder` has common set of API for both **stateful service** and **stateless service**. In general service configuration process represents a composition of **delegates** and **listeners** where all the real workload is executed.

## UseServiceType(...)

Sets the service type represented by service (default: **none**). The name of service type can be found in `ServiceManifest.xml`.

**ServiceManifest.xml**

``` xml
<ServiceManifest Name="ServicePkg" Version="1.0.0">
    <ServiceTypes>
        <!-- This is the name of service type. -->
        <StatefulServiceType ServiceTypeName="StatefulServiceType" HasPersistedState="true" />
    </ServiceTypes>
</ServiceManifest>
```

**Program.cs**

``` csharp
// Example: Set service type to the ServiceTypeName from ServiceManifest.xml.

...

.DefineStatefulService(
    serviceBuilder => 
    {
        serviceBuilder.UseServiceType("StatefulServiceType"); // <-- matches the one in ServiceManifest.xml
    })

...
```

## DefineDelegate(...)

Defines a new [delegate](https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/Defining-Delegates) to be executed on the service event. 

``` csharp
// Example: Define a delegate for stateful and stateless service.

...

.DefineStatefulService(
    serviceBuilder => 
    {
        serviceBuilder.DefineDelegate(delegateBuilder => { ... });
    })
.DefineStatelessService(
    serviceBuilder => 
    {
        serviceBuilder.DefineDelegate(delegateBuilder => { ... });
    })

...
```

## DefineAspNetCoreListener(...)

Defines a new [AspNetCoreListener](https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/Defining-Listeners#AspNetCoreListener) to be exposed as service endpoint. 

``` csharp
// Example: Define a aspnetcore listener for stateful and stateless service.

...

.DefineStatefulService(
    serviceBuilder => 
    {
        serviceBuilder.DefineAspNetCoreListener(listenerBuilder => { ... });
    })
.DefineStatelessService(
    serviceBuilder => 
    {
        serviceBuilder.DefineAspNetCoreListener(listenerBuilder => { ... });
    })

...
``` 

## DefineRemotingListener(...)

Defines a new [RemotingListener](https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/Defining-Listeners#RemotingListener) to be exposed as service endpoint. 

``` csharp
// Example: Define a remoting listener for stateful and stateless service.

...

.DefineStatefulService(
    serviceBuilder => 
    {
        serviceBuilder.DefineRemotingListener(listenerBuilder => { ... });
    })
.DefineStatelessService(
    serviceBuilder => 
    {
        serviceBuilder.DefineRemotingListener(listenerBuilder => { ... });
    })

...
```
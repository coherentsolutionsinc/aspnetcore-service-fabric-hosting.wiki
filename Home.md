## About the project

**CoherentSolutions.Extensions.Hosting.ServiceFabric** is a simple project that changes a way how you setup your Reliable Services. This package integrates with [HostBuilder][3] and allows to configure **Reliable Services** with ease using set of `builder` classes.

## Getting Started

We have both documentation and sample to get started.

### Documentation

* [Defining Services][4] - this document describes how to define one or more services.
* [Defining Delegates][5] - this document describes how to define delegates used to execute service's background jobs.
* [Defining Listeners][6] - this document describes how to define listener used to handle service's requests.

### Samples

* [Defining Service][7] - this sample demonstrates how to configure simple service.
* [Defining Multiple Service][8] - this sample demonstrates how to configure multiple services at once.
* [Hierarchical Services Registration][9] - this sample demonstrates how to use hierarchical service registrations to share registration across service listeners.

## Integration

**CoherentSolutions.Extensions.Hosting.ServiceFabric** supports:
* Configuration of Stateful or Stateless service without a need to implement any infrastructure classes (like `EventSource`, descendant from `StatefulService` or `StatelessService` etc.)
* Integration with well known packages and components:
    * **Microsoft.Extensions.Logging** ([link][1]) i.e. you can use `ILogger` and all of the events / scopes will be redirected to dedicated Event Source.
    * **Microsoft.Extensions.DependencyInjection** ([link][2]) i.e. you can request and register dependencies using standard dependency injection container.

[1]: https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/Logging
[2]: https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/Dependency-Injection
[3]: https://docs.microsoft.com/en-us/aspnet/core/fundamentals/host/generic-host?view=aspnetcore-2.1
[4]: https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/Defining-Services
[5]: https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/Defining-Delegates
[6]: https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/Defining-Listeners
[7]: https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/tree/master/samples/defining-service
[8]: https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/tree/master/samples/defining-multiple-services
[9]: https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/tree/master/samples/hierarchical-services-registration
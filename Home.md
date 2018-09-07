Welcome to the **CoherentSolutions.Extensions.Hosting.ServiceFabric** project Wiki!

Here you can find technical information, tutorials and sample applications.

## Understanding the Project

**CoherentSolutions.Extensions.Hosting.ServiceFabric** _(Project)_ is a solution designed as an extension to already existing [HostBuilder][1]. 

**Project** provides a rich configuration support for configuring [Reliable Services][11]. The configuration is based on the **service**, **delegate** and **listener** _building blocks_. All these _building blocks_ are configured by _block builders_. All _block builders_ has common API structure and share [naming conventions][2].

### Building blocks documentation

* [Defining Services][3] - this document describes how to configure **service** building block.
* [Defining Delegates][4] - this document describes how to configure **delegate** building block.
* [Defining Listeners][5] - this document describes how to configure **listener** building block.

### Infrastructure support

* [Understanding Logging][6] - this document describes how build-in logging capabilities work and how they can be configured and customized.
* [Understanding Dependency Injection][7] - this document describes how build-in dependency injection capabilities work and how the can be configured and customized.

### Samples

* [Defining Service][8] - this sample demonstrates how to configure a service.
* [Defining Multiple Service][9] - this sample demonstrates how to configure multiple services at once within single service package.
* [Hierarchical Services Registration][10] - this sample demonstrates how to use hierarchical service registrations to share registration across service listeners.
* [Service Lifecycle Events][12] - this sample demonstrates how to use delegates to react on service events.

[1]:  https://docs.microsoft.com/en-us/aspnet/core/fundamentals/host/generic-host?view=aspnetcore-2.1
[2]:  https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/Naming
[3]:  https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/Defining-Services
[4]:  https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/Defining-Delegates
[5]:  https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/Defining-Listeners
[6]:  https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/Understanding-Logging
[7]:  https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/Understanding-Dependency-Injection
[8]:  https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/tree/master/samples/defining-service
[9]:  https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/tree/master/samples/defining-multiple-services
[10]: https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/tree/master/samples/hierarchical-services-registration
[11]: https://docs.microsoft.com/en-us/azure/service-fabric/service-fabric-reliable-services-introduction
[12]: https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/tree/master/samples/service-lifecycle-events
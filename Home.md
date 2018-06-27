## Understanding the Project

Internally **CoherentSolutions.Extensions.Hosting.ServiceFabric** is an extension to [HostBuilder][1]. All the configuration infrastructure is split into _building blocks_: **service**, **delegate** and **listener**. Each _building block_ has it's own _configuration builder_.

> All _building blocks_ has common structure and share the naming and coding conventions. More information can be found [here][2].

Building blocks documentation:

* [Defining Services][3] - this document describes how to use **service** building block to configure entry point one or more **reliable services**.
* [Defining Delegates][4] - this document describes how to use **delegate** building block to configure background job execution on services `RunAsync(...)`.
* [Defining Listeners][5] - this document describes how to use **listener** building block to configure both **aspnetcore** and **remoting** listeners.

Infrastructure support:

* [Understanding Logging][6] - this document describes how build-in logging capabilities work and how they can be configured and customized.
* [Understanding Dependency Injection][7] - this document describes how build-in dependency injection capabilities work and how the can be configured and customized.

Samples:

* [Defining Service][8] - this sample demonstrates how to configure simple service.
* [Defining Multiple Service][9] - this sample demonstrates how to configure multiple services at once.
* [Hierarchical Services Registration][10] - this sample demonstrates how to use hierarchical service registrations to share registration across service listeners.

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
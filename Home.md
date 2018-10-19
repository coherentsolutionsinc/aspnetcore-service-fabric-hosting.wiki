Welcome to the **CoherentSolutions.Extensions.Hosting.ServiceFabric** project Wiki!

Here you can find technical information, tutorials and sample applications.

## About

**CoherentSolutions.Extensions.Hosting.ServiceFabric** is an extension to existing [HostBuilder][1]. This extensions provides rich configuration support for configuring [Reliable Services][11]. The configuration is structured in form of building blocks. Configuration of building blocks is done using special builders. 

There are three building blocks: **service**, **delegate** and **listener**. The **service** building block is used to define the service ex. stateful or stateless. The **delegate** and **listener** building blocks are nested within **service** and used to configure event handlers, background jobs and endpoint listeners.

### Getting Started

* [Defining Services][3] - this document describes how to configure stateful or stateless service using **service** building block.
* [Defining Delegates][4] - this document describes how to configure event handlers and background jobs using **delegate** building block.
* [Defining Listeners][5] - this document describes how to configure endpoint listeners using **listener** building block.

### Understanding the Project

* [Naming Conventions][2] - this document describes naming and behavior conventions.
* [Understanding Logging][6] - this document describes how build-in logging capabilities work and how they can be configured and customized.
* [Understanding Dependency Injection][7] - this document describes how build-in dependency injection capabilities work and how the can be configured and customized.

### Samples

* [Configuring Service][8] - this sample demonstrates how to configure a stateful service.
* [Configuring Multiple Service][9] - this sample demonstrates how to configure multiple services within one service package.
* [Configuring Custom Event Source][13] - this sample demonstrates how to use configure custom event source to be used for logging and tracing purposes.
* [Using Hierarchical Dependency Registration][10] - this sample demonstrates how to use hierarchical dependency registration.
* [Reacting On Service Lifecycle Events][12] - this sample demonstrates how to configure event handlers to react on service lifecycle events.

[1]:  https://docs.microsoft.com/en-us/aspnet/core/fundamentals/host/generic-host?view=aspnetcore-2.1
[2]:  https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/Naming
[3]:  https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/Defining-Services
[4]:  https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/Defining-Delegates
[5]:  https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/Defining-Listeners
[6]:  https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/Understanding-Logging
[7]:  https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/Understanding-Dependency-Injection
[8]:  https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/tree/master/samples/configuring-service
[9]:  https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/tree/master/samples/configuring-multiple-services
[10]: https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/tree/master/samples/using-hierarchical-dependency-registration
[11]: https://docs.microsoft.com/en-us/azure/service-fabric/service-fabric-reliable-services-introduction
[12]: https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/tree/master/samples/reacting-on-service-lifecycle-events
[13]: https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/tree/master/samples/configuring-custom-event-source
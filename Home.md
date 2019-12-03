Welcome to the **CoherentSolutions.Extensions.Hosting.ServiceFabric** project Wiki!

Here you can find technical information, tutorials and sample applications.

## About

**CoherentSolutions.Extensions.Hosting.ServiceFabric** is an extension to existing [HostBuilder][1]. The idea is to simplify configuration of [Reliable Services][11] by removing unnecessary code and improving separation of concerns. 

## Getting Started

* [Defining Services][3] - this page describes how to configure services, event handlers, background jobs and endpoints.
    * [Defining Delegates][4] - this page describes how to configure event handlers and background jobs.
    * [Defining Listeners][5] - this page describes how to configure endpoints.

## Understanding the Project

* [Naming Conventions][2] - this document describes naming and behavior conventions.
* [Understanding Logging][6] - this document describes how build-in logging capabilities work and how they can be configured and customized.
* [Understanding Dependency Injection][7] - this document describes how build-in dependency injection capabilities work and how the can be configured and customized.

## Samples

* [Configuring Service][8] - this sample demonstrates how to configure a stateful service.
* [Configuring Multiple Service][9] - this sample demonstrates how to configure multiple services within one service package.
* [Configuring Custom Event Source][13] - this sample demonstrates how to use configure custom event source to be used for logging and tracing purposes.
* [Using Hierarchical Dependency Registration][10] - this sample demonstrates how to use hierarchical dependency registration.
* [Reacting On Service Lifecycle: Routine Events][12] - this sample demonstrates how to configure event handlers to react on service lifecycle (routines) events.
* [Reacting on Service Lifecycle: Package Events][14] - this sample demonstrates how to configure event handlers to react on service lifecycle (package) events.
* [Using Local Runtime for Debugging][15] - this sample demonstrates how to use **local runtime** feature to debug **stateless service** locally without deploying it to Service Fabric cluster.

[1]:  https://docs.microsoft.com/en-us/aspnet/core/fundamentals/host/generic-host?view=aspnetcore-2.1
[2]:  https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/naming
[3]:  https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/defining-services
[4]:  https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/defining-delegates
[5]:  https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/defining-listeners
[6]:  https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/understanding-logging
[7]:  https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/understanding-dependency-injection
[8]:  https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/tree/master/samples/configuring-service
[9]:  https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/tree/master/samples/configuring-multiple-services
[10]: https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/tree/master/samples/using-hierarchical-dependency-registration
[11]: https://docs.microsoft.com/en-us/azure/service-fabric/service-fabric-reliable-services-introduction
[12]: https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/tree/master/samples/reacting-on-service-lifecycle-events
[13]: https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/tree/master/samples/configuring-custom-event-source
[14]: https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/tree/master/samples/reacting-on-service-package-events
[15]: https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/tree/master/samples/using-local-runtime
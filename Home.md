# About the project

> This page is under construction.

**CoherentSolutions.AspNetCore.ServiceFabric.Hosting** is a simple project that basically simplifies two things:

1. Configuration of stateful or stateless reliable service (based on the [IWebHost][1])
2. Configuration of **aspnetcore** application that also should be stateful or stateless reliable service by providing support for shared configuration hybrid execution that allow application to run as self-hosted **aspnetcore** application or as reliable service without future code modifications.

The core of **CoherentSolutions.AspNetCore.ServiceFabric.Hosting** is `HybridHostBuilder` class. It allows you to focus on the service configuration itself rather than on implementation of required classes and interfaces. 

`HybridHostBuilder` provides a built-in support for the following use cases:
* Build-in implementation for `StatefulService` and `StatelessService` classes with easy to understand access to `CreateServiceReplicaListeners()` and `CreateServiceInstanceListeners()` methods.
* Built-in services and dependencies registration on per-endpoint basis.

[1]: https://docs.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.hosting.iwebhost?view=aspnetcore-2.1 "interface IWebHost"

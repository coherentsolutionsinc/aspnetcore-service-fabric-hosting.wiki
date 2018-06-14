Here is a list of items we already done:

- [x] [Publish pre-release version of CoherentSolutions.AspNetCore.ServiceFabric.Hosting][8]

Here is a list of items we will implement:

* [Support for configuring ASP.NET Core Listeners][1]
  -  [x] Kestrel
  -  [ ] Web Listener

> **Developer's comment:**
>
> The goal is to have support for configuring all the types of ASP.NET Core listeners.

* [Support for configuring Remoting V1 and V2 Listeners][2]
  -  [ ] Remoting V1
  -  [x] Remoting V2

> **Developer's comment:**
>
> The goal is to have support for configuring multiple remoting listeners for both versions of remoting.

* [Support for Application Insights][5]
  - [ ] More to add..

> **Developer's comment:**
>
> The goal is to have a flexible way to configure Application Insights on a per web host basis, including support for custom events.

* [Support for Background Workers][4]
  - [ ] Provide a way to configure background worker for executing in RunAsync() method.
  - [ ] More to add..
  
> **Developer's comment:**
>
> The goal is to have a flexible way to register background workers that would be executed in both self-hosted scenarios, per web host scenarios, and per service scenarios  support for stateful and stateless service behavior.

* [Support for Event Tracing, Health and Monitoring][6]
  - [x] Create build-in implementation of `ILogger` to proxy events to ETW
  - [ ] More to add..

> **Developer's comment:**
>
> The goal is to integrate ETW, H&M into default implementations and provide a flexible way to log and report information on per web host basis, and service basis.

* [Support for advanced dependency injection scenarios][7]
  - [ ] Support for dependency injection in `ConfigureOnRun()` method
  - [x] Hierarchical services registration
  - [ ] More to add..

> **Developer's comment:**
>
> Currently `ConfigureOnRun()` action accepts IServiceProvider and implementation is forced to retrieve dependencies manually. The goal is to allow passing `Action<T, T1, ...>` as a parameter to `ConfigureOnRun()` method and perform automated dependency injection.

[1]: https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/milestone/2
[2]: https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/milestone/1
[3]: https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/milestone/3
[4]: https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/milestone/4
[5]: https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/milestone/5
[6]: https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/milestone/3
[7]: https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/milestone/6
[8]: https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/milestone/7
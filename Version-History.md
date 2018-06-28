## Version 1.0

### Announcements

* We are released!

### Breaking Changes

* Renamed `.UseEndpointName(...)` to `.UseEndpoint(...)` for both **aspnetcore** and **remoting** listeners.

## Version 0.9.4-alpha

### Breaking Changes

* Replace `ConfigureStatefulService(...)` and `ConfigureStatelessService(...)` with `DefineStatefulService(...)` and `DefineStatelessService(...)` methods. This is related to the updated behavior of these methods - previously their behavior was additive and used to configure single stateful or stateless service, now each call to `Define*Service(...)` would result in a separate service configuration flow. In general this allows to configure multiple services from the same code package in one place ([article][7]).
* Removed `ConfigureDependencies(...)` from **aspnetcore** listener because there is no generic way to override `IServiceCollection` used by `WebHostBuilder`.

### New

* A way to override dependencies container used in **service**, **delegate** and **remoting** listeners by calling `UseDependencies(...)`.
* A way to define a **delegate** to execute in service `RunAsync(...)` method ([article][6])

## Version 0.8.2-alpha

### Fixed

* A bug when ServiceType was registered multiple times ([issue][5])

## Version 0.8.1-alpha

### Announcement

* Now this package is integrates into [HostBuilder][4] and allows easy-to-use configuration flow for Reliable Services
* Renamed project to **CoherentSolutions.Extensions.Hosting.ServiceFabric** 

## Version 0.7.2-alpha

### New

* Support for Service Remoting
* Support for Hierarchical Services Registration when configuring Stateful or Stateless Service ([article][3])

## Version 0.6.3-alpha

### Fixed

* A bug when minimal configuration of `IWebHost` throw an exception ([issue][2])

## Version 0.6.2-alpha

### New

* Support for Microsoft.Extensions.Logging event redirection to ETW ([article][1]).

## Version 0.5.1-alpha

### Announcement

* The initial release. 

[1]: https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/Integration#microsoftextensionslogging---built-in-iloggerprovider
[2]: https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/issues/6
[3]: https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/Hierarchical-Services-Registration
[4]: https://docs.microsoft.com/en-us/aspnet/core/fundamentals/host/generic-host?view=aspnetcore-2.1
[5]: https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/issues/30
[6]: https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/Defining-Delegates
[7]: https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/Defining-Services#defining-multiple-services
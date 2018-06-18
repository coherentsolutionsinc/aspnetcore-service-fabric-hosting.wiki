## Version 0.8.2-alpha

* [fixed] A bug when ServiceType was registered multiple times ([issue][5])

## Version 0.8.1-alpha

* Now this package is integrates into [HostBuilder][4] and allows easy-to-use configuration flow for Reliable Services
* Renamed project to **CoherentSolutions.Extensions.Hosting.ServiceFabric** 

## Version 0.7.2-alpha

* [added] Support for Service Remoting
* [added] Support for Hierarchical Services Registration when configuring Stateful or Stateless Service ([article][3])

## Version 0.6.3-alpha

* [fixed] A bug when minimal configuration of `IWebHost` throw an exception ([issue][2])

## Version 0.6.2-alpha

* [added] Support for Microsoft.Extensions.Logging event redirection to ETW ([article][1]).

## Version 0.5.1-alpha

* The initial release. 

[1]: https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/Integration#microsoftextensionslogging---built-in-iloggerprovider
[2]: https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/issues/6
[3]: https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/Hierarchical-Services-Registration
[4]: https://docs.microsoft.com/en-us/aspnet/core/fundamentals/host/generic-host?view=aspnetcore-2.1
[5]: https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/issues/30
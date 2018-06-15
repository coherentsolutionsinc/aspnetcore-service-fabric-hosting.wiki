## Version 0.8.1-alpha

There is a significant change. Now this package is about extending [HostBuilder][4] to allow easy-to-use building flow when configuring Reliable Services.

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
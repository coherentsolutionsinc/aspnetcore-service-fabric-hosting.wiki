## About the project

**CoherentSolutions.AspNetCore.ServiceFabric.Hosting** is a simple project that changes a way how you setup your Service Fabric Reliable Services. The main idea is to simplify **Reliable Services** setup by providing a hierarchy structured way to put all configuration in one place.

The **CoherentSolutions.AspNetCore.ServiceFabric.Hosting** supports:
* Configuration of Stateful or Stateless service without a need to implement any of Service Fabric infrastructure classes.
* Integration with well known packages and components:
    * **Microsoft.Extensions.Logging** i.e. you can use `ILogger` and all of the events / scopes will be redirected to dedicated Event Source. Please see [article][1] for details.
    * **Microsoft.Extensions.DependencyInjection** i.e. you can request and register dependencies using standard approach. Please see [article][2] for details.

[1]: https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/Integration#microsoftextensionslogging---built-in-iloggerprovider
[2]: https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/Integration#microsoftextensionslogging---built-in-iloggerprovider
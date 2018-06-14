## About the project

**CoherentSolutions.AspNetCore.ServiceFabric.Hosting** is a simple project that changes a way how you setup your Service Fabric Reliable Services. 

This project was designed with tow main goals in mind:
1. Simplify **Reliable Services** setup by providing a hierarchy structured way to put all configuration in one place.
2. Allow existing **aspnetcore** applications that target both **self-hosted** execution _(in development, continues integration etc.)_ and **Service Fabric hosting** to have single entry point with hierarchy structured, inheritable and clear configuration that allows application to run as self-hosted application and as Reliable Service.

The **CoherentSolutions.AspNetCore.ServiceFabric.Hosting** supports:
* Configuration of Stateful or Stateless service without a need to implement any of Service Fabric infrastructure classes.
* Configuration of **aspnetcore** application's `IWebHost` and Stateful or Stateless service with **aspnetcore** based listeners with shared configuration.
* Integration with well known packages and components:
    * **Microsoft.Extensions.Logging** i.e. you can use `ILogger` and all of the events / scopes will be redirected to dedicated Event Source. Please see [article][1] for details.

[1]: https://github.com/coherentsolutionsinc/aspnetcore-service-fabric-hosting/wiki/Integration#microsoftextensionslogging---built-in-iloggerprovider

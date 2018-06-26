The **CoherentSolutions.Extensions.Hosting.ServiceFabric** provides a build-in integration with **Microsoft.Extensions.Logging** by providing an implementation `ILoggerProvider` class that uses a self-descriptive events of Event Tracing for Windows feature and redirects all usage of `ILogger` to the **(application type name).(service type name)** event source.

This feature is **disabled** by default but can be enabled on building block basis and configured to redirect all event with `LogLevel.Information` and above.

``` csharp
new HostBuilder()
    .DefineStatefulServiceHost(
        serviceBuilder =>
        {
            serviceBuilder
                .DefineDelegate(
                    delegateBuilder =>
                    {
                        delegateBuilder
                            // Here you can configure logger options.
                            .UseLoggerOptions(() => new ServiceHostListenerLoggerOptions());
                    })
                .DefineAspNetCoreListener(
                    listenerBuilder =>
                    {
                        listenerBuilder
                            .UseEndpointName("ServiceEndpoint")
                            // Here you can configure logger options.
                            .UseLoggerOptions(() => new ServiceHostListenerLoggerOptions());
                    })
                .DefineRemotingListener(
                    listenerBuilder =>
                    {
                        listenerBuilder
                            .UseEndpointName("ServiceEndpoint2")
                            // Here you can configure logger options.
                            .UseLoggerOptions(() => new ServiceHostListenerLoggerOptions());
                    });
        });
```
All events has the same structure (only the data in `Payload` section can differ):

``` json5 
{
  "Timestamp": "2018-06-11T12:48:27.5708317+03:00",
  "ProviderName": "AppType.StatefulServiceType", // Name of the event source (application type name).(service type name)
  "Id": 698,       
  "Message": null,                                 
  "ProcessId": 13824,
  "Level": "Informational",
  "Keywords": "0x0000000000000001", // All events written by ILogger are bound to the same keyword
  "EventName": "My Event",
  "ActivityID": null,
  "RelatedActivityID": null,
  "Payload": {
    "EndpointName": "ServiceEndpoint", // *Listeners specific*
    "EventId": 10,
    "EventName": "My Event",
    "EventCategoryName": "StatefulService.Startup",
    "EventMessage": "My Message",
    "EventStackTrace": "",
    "EventMetatada": "RequestId:0HLEHD61437SI:00000002 RequestPath:/favicon.ico",
    "ServiceName": "fabric:/App/StatefulService",
    "ServiceTypeName": "StatefulServiceType",
    "ReplicaOrInstanceId": 131731839104813560,
    "PartitionId": "\"e2785724-b5df-4dd0-ad90-dc3f97cdc97e\"",
    "ApplicationName": "fabric:/App",
    "ApplicationTypeName": "AppType",
    "NodeName": "_Node_2"
  }
}
```

> **Developer's comment:**
>
> The 'Id' and 'Message' fields of the general event structure aren't supported when using self-descriptive events in ETW. Please see Vance Morrison [comment][1].

`EventName` and `EventCategory` can be controlled when writing the events:

``` csharp
var logger = context.RequestServices.GetService<ILogger<Startup>>(); // EventCategoryName

logger.LogInformation(new EventId(-1 /* This value is ignored */, "My Event" /* EventName */), "My Message");
```

`EventMetadata` and `EventStackTrace` can be controller by settings `IncludeMetadata` and `IncludeExceptionStackTrace` properties.

``` csharp
UseLoggerOptions(
    () => new ServiceListenerLoggerOptions
    {
        IncludeMetadata = true,
        IncludeExceptionStackTrace = true
    })
```

> **Developer's comment:**
>
> `EventMetadata` contains new line separated string values passed to `logger.BeginScope()`

[1]: https://blogs.msdn.microsoft.com/vancem/2015/10/02/dynamically-defined-events-in-eventsource-v4-6/#comment-6933 "Vance Morrison's comment"
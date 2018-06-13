This page contains information about integration of `HybridHostBuilder` with external packages and components.

## Microsoft.Extensions.Logging - built-in ILoggerProvider and ILogger

The `HybridHostBuilder` provides a built-in integration with **Microsoft.Extensions.Logging** through the implementation of `ILoggerProvider` class. Internally this class uses a self-descriptive events of Event Tracing for Windows feature and redirects all usage of `ILogger` to the **(application type name).(service type name)** event source.

This feature is **enabled** by default but also can be configured on per-listener basis.

``` csharp
new HybridHostBuilder()
    .ConfigureStatefulServiceHost(
        serviceHostBuilder =>
        {
            serviceHostBuilder
                .DefineAspNetCoreListener(
                    listenerBuilder =>
                    {
                        listenerBuilder
                            .UseEndpointName("ServiceEndpoint")
                            // Here you can configure logger options.
                            .UseLoggerOptions(() => new ServiceListenerLoggerOptions());
                    })
                .DefineRemotingListener(
                    listenerBuilder =>
                    {
                        listenerBuilder
                            .UseEndpointName("ServiceEndpoint2")
                            // Here you can configure logger options.
                            .UseLoggerOptions(() => new ServiceListenerLoggerOptions());
                    });
        });
```
> **Developer's comment:**
>
> You can disable the built-in logger provider by passing `ServiceListenerLoggerOptions.Disabled` to `.UseLoggerOptions()` method.

All events has the same structure:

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
    "EndpointName": "ServiceEndpoint",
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
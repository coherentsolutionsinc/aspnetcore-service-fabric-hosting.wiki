## Integration with **aspnetcore** infrastructure

This page contains information about integration of HybridHostBuilder with different **aspnetcore** infrastructure services.

### Microsoft.Extensions.Logging - built-in ILoggerProvider

The `HybridHostBuilder` provides a built-in integration with **Microsoft.Extensions.Logging** through the implementation of `ILoggerProvider` class. Internally this class uses a self-descriptive events of Event Tracing for Windows feature and redirects all usage of `ILogger` to the **(application type name).(service type name)** event source.

This feature is **enabled** by default but also can be configured on per-endpoint basis.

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
                            .UseLoggerOptions(() => new ServiceAspNetCoreListenerLoggerOptions());
                    });
        });
```
> **Developer's comment:**
>
> You can disable the built-in logger provider by passing `ServiceAspNetCoreListenerLoggerOptions.Disabled` to `.UseLoggerOptions()` method.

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
    "RequestId": "0HLEFGVE6EUCL:00000003", // Unique request id provided by aspnetcore infrastructure
    "RequestPath": "/66272767-edc0-42ef-88cd-c20ee63d8f7b/131731872240810396/b9c14778-0d13-4836-81bc-a13ba166e02a", // Request path
    "EndpointName": "ServiceEndpoint", // Name of the endpoint
    "EventId": 10,
    "EventName": "My Event",
    "EventCategoryName": "StatefulService.Startup",
    "EventMessage": "My Message",
    "EventStackTrace": "", // Exception stacktrace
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

`RequestId`, `RequestPath` and `EventStackTrace` can be controller by settings `IncludeRequestInformation` and `IncludeExceptionStackTrace` properties.

``` csharp
UseLoggerOptions(
    () => new ServiceAspNetCoreListenerLoggerOptions
    {
        IncludeRequestInformation = true,
        IncludeExceptionStackTrace = true
    })
```

> **Developer's comment:**
>
> `RequestId` value is equivalent to [HttpContext.TraceIdentifier][2] and `RequestPath` is equivalent to [HttpContext.Request.PathBase][3]

[1]: https://blogs.msdn.microsoft.com/vancem/2015/10/02/dynamically-defined-events-in-eventsource-v4-6/#comment-6933 "Vance Morrison's comment"
[2]: https://docs.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.http.httpcontext.traceidentifier?view=aspnetcore-2.1 "HttpContext.TraceIdentifier"
[3]: https://docs.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.http.httprequest.pathbase?view=aspnetcore-2.1 "HttpContext.HttpRequest.PathBase"
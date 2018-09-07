All _building blocks_ have integration with the **Microsoft.Extensions.Logging**. This is done using custom implementation of `ILoggerProvider` class. All entries written using `ILogger<TCategory>` are redirected to ETW pipeline with **(application type name).(service type name)** event source.

## Configuration

The logging should be enabled by _building block_ basis (this configuration **doesn't** flow between levels). In order to enable logging the one should call `UseLoggerOptions(...)` method on the _building block_ and provide implementation of `IServiceHostLoggerOptions` with `IServiceHostLoggerOptions.LogLevel` different from `None`.

**IServiceHostLoggerOptions.cs**

``` csharp
public interface IServiceHostLoggerOptions
{
    // The level of events to redirect.
    //
    // Please see: https://docs.microsoft.com/en-us/dotnet/api/microsoft.extensions.logging.loglevel?view=aspnetcore-2.1
    LogLevel LogLevel { get; }

    // Indicates whether metadata items set as ILogger.BeginScope<TState>(...)
    // should be transforment to string and included in the event entry.
    //
    // Each nested call to ILogger.BeginScope<TState>(...) will result in a
    // new line sin metadata string.
    bool IncludeMetadata { get; }

    // Indicates whether exception stacktrace should be included in the event entry.
    bool IncludeExceptionStackTrace { get; }
}
```

**Program.cs**

``` csharp
// Example: Configuring logging for Delegate, AspNetCoreListener and RemotingListener.

new HostBuilder()
    .DefineStatefulServiceHost(
        serviceBuilder =>
        {
            serviceBuilder
                .DefineDelegate(
                    delegateBuilder =>
                    {
                        delegateBuilder
                            .UseLoggerOptions(() => { ... });
                    })
                .DefineAspNetCoreListener(
                    listenerBuilder =>
                    {
                        listenerBuilder
                            .UseLoggerOptions(() => { ... });
                    })
                .DefineRemotingListener(
                    listenerBuilder =>
                    {
                        listenerBuilder
                            .UseLoggerOptions(() => { ... });
                    });
        });
```

Infrastructure provide an implementation of `IServiceHostListenerLoggerOptions` in form of `ServiceHostListenerLoggerOptions`. The implementation has the following defaults: `LogLevel = LogLevel.Information`, `IncludeMetadata = true` and `IncludeExceptionStackTrace = true`.

The events are written using existing `ILogger` API. In order to provide more information and be more specific the executing code can specify both `EventName` and `EventCategory`. The `EventCategory` is automatically set when `ILogger<T>` is obtained while `EventName` should be set explicitly using `EventId` structure.

``` csharp
// Example: Writing an "My message" event with "My Event" event name that falls into "Startup" event category.

var logger = context.RequestServices.GetService<ILogger<Startup>>();

logger.LogInformation(new EventId(-1 /* This value is ignored */, "My Event"), "My Message");
```

## Output

All events entries written to ETW pipeline has common structure (the only different is the free form data in `Payload` section).

**Common**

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
    "EventId": 10,
    "EventName": "My Event",
    "EventCategoryName": "StatefulService.Startup",
    "EventMessage": "My Message",
    "EventStackTrace": "", // Exception stack trace.
    "EventMetatada": "", // Metadata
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

It is worth mentioning that `Id` and `Message` fields of the event structure aren't supported when using self-descriptive events in ETW. Please see Vance Morrison [comment](https://blogs.msdn.microsoft.com/vancem/2015/10/02/dynamically-defined-events-in-eventsource-v4-6/#comment-6933).

**Listener specific**

When events are written from **listener** the event `Payload` contains additional field - `EndpointName` that is set to endpoint resource name represented by **listener**.
# Extend Logging

The Platform reads Serilog configuration from the **appsettings.json** file and can also be configured from the code. To achieve this, Platform provides `ILoggerConfigurationService` interface that allows users writing and adding their own sinks or making customizations. 

```json title="appsettings.json"
UseSerilog((context, services, loggerConfiguration) =>
{
    // read from configuration
    _ = loggerConfiguration.ReadFrom.Configuration(context.Configuration);
    // enrich configuration from external sources
    var configurationServices = services.GetService<IEnumerable<ILoggerConfigurationService>>();
    foreach (var service in configurationServices)
    {
        service.Configure(loggerConfiguration);
    }
})
```

This code shows how Serilog is being initialized in the Platform:

1. First the `loggerConfiguration` objects are initialized from the configuration sections and then passed to a list of external services. To implement your own config services, first create a class that inherits `ILoggerConfig` and implement it. For example, this is the implementation for the Azure Application Insights sink:

    ```json title="appsettings.json"
    public class ApplicationInsightsLoggerConfiguration : ILoggerConfigurationService
    {
        private readonly TelemetryConfiguration _configuration;
        public ApplicationInsightsLoggerConfiguration(TelemetryConfiguration configuration)
        {
            _configuration = configuration;
        }
        public void Configure(LoggerConfiguration loggerConfiguration)
        {
            loggerConfiguration.WriteTo.ApplicationInsights(telemetryConfiguration: _configuration,
            telemetryConverter: TelemetryConverter.Traces,
            restrictedToMinimumLevel: Serilog.Events.LogEventLevel.Error);
        }
    }
    ```

1. Register the implementation in module.cs Initialize method of your external module:

    ```json title="appsettings.json"
    public void Initialize(IServiceCollection serviceCollection)
    {
        serviceCollection.AddTransient<ILoggerConfigurationService, ApplicationInsightsLoggerConfiguration>();
    }
    ```

Your custom logging configuration service is now registered and applied by the Platform.

## Send logs and sign-in events to your SIEM

The Platform writes its logs through Serilog. They can reach your SIEM in the following ways:

* **Serilog sink**: Add the sink for your SIEM in a module, as described above.
* **OpenTelemetry**: The [Open Telemetry module](../../Extensibility/opentelemetry.md) sends logs over OTLP to your collector, which passes them on.
* **Application Insights**: The [Application Insights module](application-insights.md) sends logs to Azure.

Sign-in attempts are sent separately. Each attempt, successful or failed, raises `UserSignInAttemptEvent`. The [Event Bus module](../Event-Driven-Development/event-bus.md) can forward it to Azure Event Grid, and from there it can go to your SIEM.

!!! note
    The event contains the user name, the outcome, the failure reason, and the sign-in type. The IP address, host, and user agent are only in the [sign-in log](/platform/user-guide/latest/security/sign-in-log). For API calls with basic authentication, only failed attempts raise the event.

## References

* [Serilog library](http://serilog.net/)

* [Serilog ASP .NET Core](https://github.com/serilog/serilog-aspnetcore)

* [Settings configuration](https://github.com/serilog/serilog-settings-configuration)

* [Provided sinks](https://github.com/serilog/serilog/wiki/Provided-Sinks)



<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../application-insights">← Application Insights </a>
    <a href="../seq-module">Seq log module →</a>
</div>

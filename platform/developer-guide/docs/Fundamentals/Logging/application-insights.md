# MS Azure Application Insights 

Azure Application Insights is a monitoring and diagnostics service provided by Microsoft Azure that allows you to collect and analyze telemetry data. In Virto Commerce, it collects metrics, application telemetry data, and application trace logging data within the Application Insights module.

## Virto Commerce Application Insights module

Application Insights was integrated to the VC Platform till the release of 3.314.0 version, where it was replaced with Serilog library. 

You can still use MS Azure Application Insights by installing it separately as a module:

* Without extra settings.
* Setting the required configurations if you prefer a customized version.

Starting with version 3.1007.0, the module uses Application Insights SDK 3.x, which is built on OpenTelemetry. Telemetry still goes to the same Application Insights resource. If you upgrade from an earlier version, read [Upgrade to Application Insights SDK 3.x](#upgrade-to-application-insights-sdk-3x) first.

[![Install Latest Release](media/latest_release.png)](https://github.com/VirtoCommerce/vc-module-app-insights/releases)

## Application Insights module сonfiguration

Configuring the Application Insights module includes:

* [Configuring telemetry from the appsettings.json file.](application-insights.md#configure-telemetry-from-appsettingsjson-file)
* [Configuring logging from the appsettings.json file.](application-insights.md#configure-logging-from-appsettingsjson-file)
* [Configuring logging from code.](application-insights.md#configure-logging-from-code)
* [Exporting traces and metrics of modules.](application-insights.md#export-traces-and-metrics-of-modules)

### Configure telemetry from appsettings.json file

Without a connection string, the module does not register telemetry and writes an information message to the log. To send data to Application Insights:

{% include-markdown "../../Configuration-Reference/appsettingsjson.md" start="<!--AppInsights2-start-->" end="<!--AppInsights2-end-->" %}

Values used are described below:

{% include-markdown "../../Configuration-Reference/appsettingsjson.md" start="<!--AppInsights1-start-->" end="<!--AppInsights1-end-->" %}


### Configure logging from appsettings.json file

The module includes a Serilog [sink](https://github.com/serilog-contrib/serilog-sinks-applicationinsights) for writing events to Microsoft Application Insights. Enable Application Insights logging by updating the following Serilog configuration sections:

{% include-markdown "../../Configuration-Reference/appsettingsjson.md" start="<!--AppInsights3-start-->" end="<!--AppInsights3-end-->" %}

Make sure to specify the **telemetryConverter** with the full type and assembly name. A connection string is optional if provided via the **APPLICATIONINSIGHTS_CONNECTION_STRING** environment variable.

### Configure logging from code

To configure Serilog's Application Insights sink in code:

1. Use special `ILoggerConfigurationService` interface:

      ```cs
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

1. Register the `Initialize` method in **module.cs**:

      ```cs
      public void Initialize(IServiceCollection serviceCollection)
      {
         serviceCollection.AddTransient<ILoggerConfigurationService, ApplicationInsightsLoggerConfiguration>();
      }
      ```

The Application Insights sink is now registered and logs are sent to Application Insights.

!!! warning
    In the Application Insights module 3.1007.0 and higher, `TelemetryConfiguration` is registered only when a connection string is set. Register a service that requires it in the constructor only on environments with a connection string.

### Export traces and metrics of modules

Modules can publish their own traces and metrics. The Application Insights module 3.1007.0 and higher exports them only if you list their names in the `OpenTelemetry` section. For example, to export the telemetry of background jobs from the Background Jobs module 3.1055.0 and higher and the cache metrics of the Platform:

```json title="appsettings.json"
{
  "OpenTelemetry": {
    "Sources": [ "VirtoCommerce.BackgroundJobs" ],
    "Meters": [ "VirtoCommerce.BackgroundJobs", "VirtoCommerce.Platform.Caching" ]
  }
}
```

The values must be JSON arrays. The [Open Telemetry module](../../Extensibility/opentelemetry.md) reads the same lists, so one configuration controls both modules.

### Find xAPI requests

xAPI requests are recorded under the names of their GraphQL operations, with tags for the operation type, root fields and error codes. See [Inspecting requests in Application Insights](../../GraphQL-Storefront-API-Reference-xAPI/troubleshooting.md#inspecting-requests-in-application-insights).

## Upgrade to Application Insights SDK 3.x

SDK 2.x and 3.x cannot work together in one application. Plan the upgrade for the Platform, the modules, and your custom code at the same time.

### Upgrade modules together

If you install the Application Insights module 3.1007.0 or higher, upgrade the following components in the same deployment:

| Component | Minimum version | Reason |
| --- | --- | --- |
| Platform | 3.1097.0, or 3.1101.0 with Audit Log | Required by these modules. The Platform skips the SDK 2.x libraries that other modules may still contain. |
| xAPI | 3.1031.0 | Earlier versions use the SDK 2.x interfaces. |
| Background Jobs | 3.1055.0 | Earlier versions send telemetry through SDK 2.x. |
| Audit Log, if installed | 3.1007.0 | Versions 3.1005.x and lower use the SDK 2.x interfaces and do not load. Version 3.1006.0 loads, but captures fewer HTTP dependencies. |

A module that uses a removed interface fails to load with an error similar to the following:

```text
Could not load type 'Microsoft.ApplicationInsights.Extensibility.ITelemetryInitializer' from assembly 'Microsoft.ApplicationInsights'
```

If you cannot upgrade all these components, stay on the Application Insights module 3.1005.0.

### Update configuration

The following keys changed in the `VirtoCommerce:ApplicationInsights` section:

| Key | Change |
| --- | --- |
| `SamplingOptions:Adaptive:MaxTelemetryItemsPerSecond` | Now limits the number of traces per second, not the number of telemetry items. |
| Other `SamplingOptions:Adaptive` keys | Removed. |
| `SamplingOptions:Fixed:SamplingPercentage` | Works as before. |
| `SamplingOptions:IncludedTypes`, `SamplingOptions:ExcludedTypes` | No longer have an effect. SDK 3.x does not support sampling by telemetry type. |
| `EnableSqlCommandTextInstrumentation`, `EnableLocalSqlCommandTextInstrumentation` | No longer have an effect. |

You can leave the old keys in **appsettings.json**, but it is better to remove them.

Also check the following:

* Set the connection string in `ApplicationInsights:ConnectionString` or in the **APPLICATIONINSIGHTS_CONNECTION_STRING** environment variable. The module does not read an instrumentation key.
* If you use dashboards or queries over background job telemetry, [add its source and meter to the configuration](#export-traces-and-metrics-of-modules).
* If you use Profiler, note that the module now uses the Azure Monitor Profiler package, which is in preview. If Profiler cannot start, the error is logged and the Platform keeps running.

### Update custom modules

SDK 3.x has no `ITelemetryProcessor` and `ITelemetryInitializer`. A custom module that implements them does not work with the Application Insights module 3.1007.0 and higher. To update it:

1. Remove references to the `Microsoft.ApplicationInsights` 2.x packages.
1. Replace the implementations according to their purpose:

    | Purpose | Replacement |
    | --- | --- |
    | Exclude requests by path. | Call `AddIgnoreRequestTelemetry` from the `VirtoCommerce.ApplicationInsights.Core` package. |
    | Exclude other telemetry or add properties to it. | Create an OpenTelemetry processor that inherits `BaseProcessor<Activity>`. |
    | Report another response code for a request. | Set the `TelemetryTags.ResponseStatusCodeOverride` tag on the request activity. This requires the Application Insights module 3.1008.0 or higher. |

1. Test the module with and without the Application Insights module if the dependency on it is optional.

To exclude requests by path, add a rule to the `Initialize` method. The rule matches requests whose path contains the first argument. The optional `exceptWhenTag` argument keeps the requests that have the specified tag:

```cs title="Module.cs"
using VirtoCommerce.ApplicationInsights.Core.Telemetry;

public void Initialize(IServiceCollection serviceCollection)
{
    serviceCollection.AddIgnoreRequestTelemetry("/my-endpoint");
}
```

If the dependency on the Application Insights module is optional, call this method only when the module is installed: implement `IHasModuleService` in your `Module` class and check `ModuleService.IsInstalled("VirtoCommerce.ApplicationInsights")`. Also add `VirtoCommerce.ApplicationInsights.Core.dll` to the **module.keep** file, so that your module starts without it.

To exclude or enrich other telemetry, create a processor:

```cs title="MyTelemetryProcessor.cs"
using System.Diagnostics;
using OpenTelemetry;

public class MyTelemetryProcessor : BaseProcessor<Activity>
{
    public override void OnEnd(Activity activity)
    {
        // Add a property. Replaces ITelemetryInitializer
        activity.SetTag("my.property", "value");

        // Do not export the activity. Replaces ITelemetryProcessor
        if (activity.GetTagItem("url.path")?.ToString() == "/my-endpoint")
        {
            activity.ActivityTraceFlags &= ~ActivityTraceFlags.Recorded;
        }
    }
}
```

Register it in the `Initialize` method. This code requires the `OpenTelemetry.Extensions.Hosting` package:

```cs title="Module.cs"
using OpenTelemetry.Trace;

serviceCollection.AddOpenTelemetry()
    .WithTracing(tracing => tracing.AddProcessor(new MyTelemetryProcessor()));
```

![Readmore](media/readmore.png){: width="25"} [Breaking changes in Application Insights SDK 3.x](https://github.com/microsoft/ApplicationInsights-dotnet/blob/main/BreakingChanges.md)

![Readmore](media/readmore.png){: width="25"} [Migration guidance for Application Insights SDK 3.x](https://github.com/microsoft/ApplicationInsights-dotnet/blob/main/MigrationGuidance.md)

<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../how-to-update">← Updating to Serilog integrated version </a>
    <a href="../extended-logging">Extended logging →</a>
</div>
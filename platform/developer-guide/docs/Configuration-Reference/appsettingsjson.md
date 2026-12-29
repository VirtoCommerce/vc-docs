# Appsettings.json

As Virto Commerce Platform is an ASP.NET Core based application, it can be configured as described in [this Microsoft article](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/configuration/?view=aspnetcore-3.1).

## Location

The **appsettings.json** file lives in the application root, next to the Platform binaries. In the source, it is at **src/VirtoCommerce.Platform.Web/appsettings.json**. The Platform loads it first, then layers environment overrides such as **appsettings.Development.json** and **appsettings.Production.json**, followed by environment variables, on top of it.

## Configuration settings

The configuration keys are hierarchical, and the most convenient way to manage them is to work with the **appsettings.json** file. The following sections, organized by configuration node and alphabetically, show the general structure of the file, provide defaults, and explain what each key is.

!!! note
    All settings listed below are optional unless marked **Required**.

### ConnectionStrings

These **required** settings represent connection strings for VC Platform and modules.

| Node                                    | Default or sample value                      | Description                                                                         |
| --------------------------------------- | ---------------------------------------------| ------------------------------------------------------------------------------------|
| ConnectionStrings.VirtoCommerce         | Data Source=(local)                          | The server name or network address of the SQL Server instance hosting the Virto Commerce database. This can be **(local)** for a local SQL Server instance or a specific server name/IP address. |
| ConnectionStrings.VirtoCommerce.InitialCatalog | VirtoCommerce3.net8                   | The name of the SQL Server database where the Virto Commerce Platform data is stored. This database contains all the necessary tables and data for the Platform to operate. |
| ConnectionStrings.VirtoCommerce.PersistSecurityInfo | true<br>false                    | When set to **true**, this option allows security-sensitive information, such as the password, to be retained after the connection is made. |
| ConnectionStrings.VirtoCommerce.UserID  | virto                                        | The username used to authenticate the connection to the SQL Server database. This user must have sufficient permissions to access and manage the database. |
| ConnectionStrings.VirtoCommerce.Password | virto                                       | The password associated with the specified **UserID** for authenticating the connection to the SQL Server database. |
| ConnectionStrings.VirtoCommerce.ConnectTimeout | 30                                    | Specifies the number of seconds to wait before timing out when trying to establish a connection to the SQL Server. A value of 30 seconds is commonly used. |
| ConnectionStrings.VirtoCommerce.TrustServerCertificate | true                          | When set to **true**, this option allows the connection to proceed without validating the SQL Server's SSL certificate. This is often used in development environments where a trusted certificate might not be available. |
| ConnectionStrings:VirtoCommerce.Auth    |                                              | Optional. The connection string of a separate security (authorization) database that holds the Identity and OpenIddict tables, such as **AspNetUsers**. The key name is **VirtoCommerce.Auth**, next to **VirtoCommerce** in the **ConnectionStrings** section.<br>If not set, the **VirtoCommerce** connection string is used. See [Security database connection string](#security-database-connection-string).<br>Available from Platform 3.1099.0. |


**Example**

```json title="appsettings.json"
"ConnectionStrings": {
    "VirtoCommerce": "Data Source=(local);Initial Catalog=VirtoCommerce3.net8;Persist Security Info=True;User ID=virto;Password=virto;Connect Timeout=30;TrustServerCertificate=True;"
```

The example above authenticates with a **UserID** and **Password**. On Azure SQL, the connection string can instead point to a managed identity, with no password stored anywhere.

![Readmore](media/readmore.png){: width="20"} [Configure Microsoft Entra-only authentication for Azure SQL](../Fundamentals/Persistence/DB-Agnostic/azure-sql-entra-only-authentication.md)

#### Security database connection string

Starting with Platform 3.1099.0, the security database can have its own connection string, **VirtoCommerce.Auth**. The Platform reads it as a standard connection string, so you can set it in the **ConnectionStrings** section of **appsettings.json**, with the `ConnectionStrings__VirtoCommerce.Auth` environment variable, or with the prefixed connection string settings of Azure App Service (`SQLAZURECONNSTR_`, `CUSTOMCONNSTR_`).

The Platform resolves the security database connection string in this order:

1. `ConnectionStrings:VirtoCommerce.Auth`.
1. `Auth:ConnectionString`. This key still works but is obsolete.
1. `ConnectionStrings:VirtoCommerce`.

A value that is present but empty falls through to the next source.

**Example**

```json title="appsettings.json"
"ConnectionStrings": {
    "VirtoCommerce": "Data Source=(local);Initial Catalog=VirtoCommerce3.net8;Persist Security Info=True;User ID=virto;Password=virto;Connect Timeout=30;TrustServerCertificate=True;",
    "VirtoCommerce.Auth": "Data Source=(local);Initial Catalog=VirtoCommerceAuth;Persist Security Info=True;User ID=virto;Password=virto;Connect Timeout=30;TrustServerCertificate=True;"
}
```

!!! note
    In module code, open the security database with the `GetAuthConnectionString()` extension method of `IConfiguration` (namespace `VirtoCommerce.Platform.Security.Extensions`) instead of reading `Auth:ConnectionString`. The method uses the same resolution order as the Platform. The `Auth:ConnectionString` key is marked obsolete with the `VC0016` diagnostic.

###  VirtoCommerce

This configuration node defines the system settings of the VC Platform.

| Node                          | Default or sample value                                   | Description                                                                       |
|-------------------------------|-----------------------------------------------------------|-----------------------------------------------------------------------------------|
| LicenseActivationUrl          | https://license.virtocommerce.org/api/licenses/activate/  | The URL used to activate the Virto Commerce Platform license.                     |
| SampleDataUrl                 | https://virtocommerce.azureedge.net/sample-data           | URL for downloading sample data during the initial setup of the Virto Commerce Platform.   |
| DiscoveryPath                 | ./modules                                                 | The relative or absolute file system path where the Platform will discover installed modules. |
| DefaultExportFolder           | export                                                    | The folder, relative to the asset storage root, where the Backup and Restore module writes exported backup files. |
| DefaultExportFileName         | vc_backup_{0:yyyyMMddHHmmss}.zip                          | The file name template used for generated backup files. The **{0}** placeholder is replaced with the backup creation timestamp. |
| LocalUploadFolderPath         | app_data/uploads                                          | **Required.** The local file system folder used to temporarily store uploaded files, including backup archives selected for restore. |
| AllowInsecureHttp             | false                                            | Controls how the OpenID Connect server (ASOS) handles requests arriving on non-HTTPS endpoints. When set to **false**, it helps mitigate man-in-the-middle attacks. |
| UseResponseCompression        | false <br> true                                          | Enables or disables response compression to improve performance.                 |
| Settings                      | ![Read more](media/readmore.png){: width="20"} [Settings](#settings) | Configures global and tenant-level platform settings, including default values, enforced (forced) values, and visibility of specific parameters. |
| Hangfire                      | ![Read more](media/readmore.png){: width="20"} [Hangfire](#hangfire)  | Configures background processing settings, including job storage options and retry mechanisms. |
| ApplicationInsights           | ![Read more](media/readmore.png){: width="20"} [ApplicationInsights](#application-insights) | Manages telemetry settings and sampling options for Application Insights.|
| Swagger                       | ![Read more](media/readmore.png){: width="20"} [Swagger](#swagger)| Manages the Swagger documentation engine.     |
| GraphQL                       | ![Read more](media/readmore.png){: width="20"} [GraphQL](#graphql) | Specifies which authentication types are not allowed when accessing GraphQL endpoints. |
| GraphQLPlayground             | ![Read more](media/readmore.png){: width="20"} [GraphQLPlayground](#graphqlplayground) | Controls whether the GraphQL Playground is enabled, allowing access to the GraphQL UI and schemas. |
| PlatformUI                    | ![Read more](media/readmore.png){: width="20"} [PlatformUI](#platformui)| Manages the Platform's user interface.                                            |
| AI                            | ![Read more](media/readmore.png){: width="20"} [AI](#ai) | Sets the Virto OZ addresses that the AI module uses. |



#### AI

This node sets the Virto OZ addresses that the **AI** module uses. The module reads the node at start, so a change requires a Platform restart.

| Node                 | Default or sample value           | Description |
| -------------------- | --------------------------------- | ----------- |
| VirtoOzUrl           | https://virtooz.govirto.com       | The Virto OZ base URL. The back-office chat is served from it, and the Virto OZ sign-in return address is built on it. Must be an absolute HTTPS URL without a query or fragment. Any other value stops the Platform at start. |
| VirtoOzManagementUrl | https://virtooz-admin.govirto.com | The Virto OZ Management base URL. The Platform registers with Virto OZ through it. Must be an absolute HTTPS URL. Any other value stops the Platform at start. |
| ChatbotUrl           |                                   | Deprecated. Use **VirtoOzUrl** instead. Read only when **VirtoOzUrl** is empty. |

Both addresses default to the Virto OZ service, which every Platform connects to, test and staging ones included. Change them only to connect the Platform to another Virto OZ installation.

The module stores the subscription key encrypted with the Platform's ASP.NET Core Data Protection keys. Keep these keys across deployments, in Redis with persistence on or in a kept key folder. Otherwise, the subscription key has to be saved again after every redeployment.

**Example**

```json title="appsettings.json"
{
  "VirtoCommerce": {
    "AI": {
      "VirtoOzUrl": "https://virtooz.govirto.com",
      "VirtoOzManagementUrl": "https://virtooz-admin.govirto.com"
    }
  }
}
```

![Readmore](media/readmore.png){: width="25"} [Connect the Platform to Virto OZ](/platform/user-guide/latest/ai/connecting-virto-oz)

#### Application Insights

This node adds and customizes the Application Insights section. It describes the Application Insights module 3.1007.0 and higher. For the keys that no longer have an effect, see [Upgrade to Application Insights SDK 3.x](../Fundamentals/Logging/application-insights.md#upgrade-to-application-insights-sdk-3x).

<!--AppInsights1-start-->

| Node                                         | Default or sample value                                   | Description                                                      |
| ---------------------------------------------| ----------------------------------------------------------| -----------------------------------------------------------------|
| SamplingOptions.Processor                                 | Adaptive <br> Fixed      | The sampling method:<br>**Adaptive**: limits the number of traces sent per second.<br>**Fixed**: sends a fixed share of telemetry.<br>Learn more about [sampling](https://learn.microsoft.com/en-us/azure/azure-monitor/app/sampling). |
| SamplingOptions.Adaptive.MaxTelemetryItemsPerSecond       | 5                        | Maximum number of traces sent per second in adaptive sampling. |
| SamplingOptions.Fixed.SamplingPercentage                  | 100                      | Percentage of telemetry sent in fixed sampling, from 0 to 100.|
| EnableProfiler                                            | false                    | Enables Application Insights Profiler, which collects performance traces of the application.|
| IgnoreSqlTelemetryOptions.QueryIgnoreSubstrings           | [HangFire]., sp_getapplock, sp_releaseapplock | Excludes SQL Server dependencies whose query text contains any of these strings, for example, internal Hangfire queries. |

<!--AppInsights1-end-->


**Example**

To configure telemetry: 

<!--AppInsights2-start-->


1. Set the connection string of your Application Insights resource. You can also set it in the **APPLICATIONINSIGHTS_CONNECTION_STRING** environment variable:
    ```json title="appsettings.json"
    {
      "ApplicationInsights": {
        "ConnectionString": "<Copy connection string from Application Insights Resource Overview>"
      }
    }
    ```

1. Configure Platform Application Insights telemetry behavior inside the `VirtoCommerce:ApplicationInsights` section: 
    ```json title="appsettings.json"
    {
      "VirtoCommerce": {
        "ApplicationInsights": {
          "SamplingOptions": {
            "Processor": "Adaptive",
            "Adaptive": {
              "MaxTelemetryItemsPerSecond": "5"
            },
            "Fixed": {
              "SamplingPercentage": 90
            }
          },
          "EnableProfiler": false,
          "IgnoreSqlTelemetryOptions": {
            "QueryIgnoreSubstrings": [
              "[HangFire].",
              "sp_getapplock",
              "sp_releaseapplock"
            ]
          }
        }
      }
    }
    ```

<!--AppInsights2-end-->

Telemetry is now configured for the Platform.

The module includes a [sink](https://github.com/serilog-contrib/serilog-sinks-applicationinsights) for Serilog that writes events to Microsoft Application Insights. To enable it, update the `Serilog` section in `appsettings.json`:

<!--AppInsights3-start-->


```json title="appsettings.json"
{
  "Serilog": {
    "Using": [
      "Serilog.Sinks.ApplicationInsights"
    ],
    "WriteTo": [
      {
        "Name": "ApplicationInsights",
        "Args": {
          "connectionString": "<Copy connection string from Application Insights Resource Overview>",
          "telemetryConverter": "Serilog.Sinks.ApplicationInsights.TelemetryConverters.TraceTelemetryConverter, Serilog.Sinks.ApplicationInsights",
          "restrictedToMinimumLevel": "Error"
        }
      }
    ]
  }
}
```

<!--AppInsights3-end-->

The **telemetryConverter** has to be specified with the full type name and the assembly name. A **connectionString** can be omitted if it's supplied in the **APPLICATIONINSIGHTS_CONNECTION_STRING** environment variable.

#### GraphQL

This node configures GraphQL-specific Platform settings.

|Node                                                                  | Default or sample value  | Description                                                              |
|----------------------------------------------------------------------|--------------------------|--------------------------------------------------------------------------|
| ForbiddenAuthenticationTypes| ["Identity.Application"] | Specifies which authentication types are not allowed when accessing GraphQL endpoints. Helps prevent accidental use of cookie-based authentication in API contexts. |

**Example**

```json title="appsettings.json"
{
  "VirtoCommerce": {
    "GraphQL": {
      "ForbiddenAuthenticationTypes": [
        "Identity.Application"
      ]
    },
  }
}
```

#### GraphQLComplexityValidation

This node configures query complexity validation for GraphQL in the Virto Commerce Platform. When enabled, it limits the depth and complexity of incoming GraphQL queries to protect the platform from resource-intensive or malicious requests.

| Node | Default or sample value | Description |
|---|---|---|
| Enable | true<br>false | Enables or disables GraphQL complexity validation. |
| IgnoreIntrospection | false<br>true | When set to **true**, disables complexity validation for introspection queries. Set to **false** by default. |
| MaxDepth | unlimited | Limits the maximum nesting depth of a query. Unlimited by default. |
| MaxComplexity | unlimited | Limits the total complexity score of a query. Unlimited by default. |
| ScalarFieldImpact | 1 | The complexity score assigned to each scalar field. |
| ObjectFieldImpact | 1 | The complexity score assigned to each object field. |
| ListImpactMultiplier | 20 | The multiplier applied to the complexity score of list fields, representing the average number of items returned. |

**Recommended values for production**

The values below were measured against the GraphQL operations of the Virto Commerce Frontend (vc-frontend) and checked with the storefront: catalog, search, product, cart and checkout, account, company and lists pages work without rejected requests.

```json title="appsettings.json"
{
  "VirtoCommerce": {
    "GraphQLComplexityValidation": {
      "Enable": true,
      "IgnoreIntrospection": true,
      "MaxDepth": 15,
      "MaxComplexity": 1000000,
      "ListImpactMultiplier": 5
    }
  }
}
```

* **MaxDepth 15.** The deepest storefront operation has depth 8.
* **ListImpactMultiplier 5.** A list field with a `first` argument is counted by that argument. A list field without it (for example, the line items of a cart) is counted as 5 items. With the default of 20, ordinary storefront operations reach about 150,000, because nested lists multiply at each level.
* **MaxComplexity 1,000,000.** With the multiplier of 5, storefront operations stay under 26,000 at a page size of 100. The exception is the wish lists query, which requests all lists of a user (`first: 9999`) and reaches about 560,000.
* **IgnoreIntrospection true.** Tools that read the schema keep working. Turn the GraphQL Playground off in production (see [GraphQLPlayground](#graphqlplayground)).

A rejected request gets the `COMPLEXITY` error code with the computed value, for example *Query is too complex to execute. Complexity is 1200000; maximum allowed on this endpoint is 1000000.* Before you enable the limits, run the queries of your custom storefront, integrations and back-office apps against a test installation with these settings. If a query you need is rejected, reduce its page size or nesting, or raise the limit.

#### GraphQLPlayground

This node controls the availability of the GraphQL Playground interface.

|Node                           | Default or sample value  | Description                                                                                        |
|-------------------------------|--------------------------|----------------------------------------------------------------------------------------------------|
| GraphQLPlayground.Enable      | true<br>false            | Controls whether the GraphQL Playground is enabled, allowing access to the GraphQL UI and schemas. The default is **true**. Starting with Platform 3.1108.0, the default is **false** in Production mode. |
| GraphQLPlayground.RequireAuthorization | false<br>true   | Available from xAPI 3.1039.0. If set to **true**, only administrators and users with the `platform:developer-tools:access` permission can open the GraphQL Playground and read the schema. The default is **false**. |


```json title="appsettings.json"
{
  "VirtoCommerce": {
    "GraphQLPlayground": {
      "Enable": true,
      "RequireAuthorization": true
    }
  }
}
```

`RequireAuthorization` does not turn the playground on. To use the playground in Production mode, set both values to **true**. Restart the Platform after you change them.

![Readmore](media/readmore.png){: width="25"} [Limiting access to GraphiQL](../GraphQL-Storefront-API-Reference-xAPI/graphiql.md#limit-access-to-graphiql)



#### Hangfire

This node configures the background processing settings for Hangfire in the Virto Commerce Platform. 

|Node                                                                  | Default or sample value  | Description                                                   |
|----------------------------------------------------------------------|--------------------------|----------------------------------------------------------------|
| JobStorageType                                                       | Database                 | Specifies the storage type for Hangfire jobs.                     |
| UseHangfireServer                                                    | true                     | Controls whether the Hangfire server is enabled for processing background jobs.  |
| AutomaticRetryCount                                                  | 2                        | Sets the maximum number of retry attempts for failed background jobs. |
| SqlServerStorageOptions.CommandBatchMaxTimeout                       | 00:05:00                 | The maximum timeout for batching commands in Hangfire's SQL Server storage.       |
| SqlServerStorageOptions.SlidingInvisibilityTimeout                   | 00:05:00                 | Time after which a job is marked as invisible if not processed.                   |
| SqlServerStorageOptions.QueuePollInterval                            | 00:00:00                 | Interval between polls for new jobs in the queue.                                 |
| SqlServerStorageOptions.UseRecommendedIsolationLevel                 | true                     | Whether to use the recommended isolation level for transactions.                  |
| SqlServerStorageOptions.UseIgnoreDupKeyOption                        | true                     | Option to ignore duplicate keys in the database.                                  |
| SqlServerStorageOptions.UsePageLocksOnDequeue                        | true                     | Enables page locks when dequeuing jobs to improve performance.                    |
| SqlServerStorageOptions.DisableGlobalLocks                           | true                     | Disables global locks to optimize performance in multi-node environments.         |
| SqlServerStorageOptions.EnableHeavyMigrations                        | true                     | Enables heavy migrations, which may be necessary for certain schema updates.      |
| SqlServerStorageOptions.TryAutoDetectSchemaDependentOptions          | false                    | Option to automatically detect schema-dependent options.                          |
| SqlServerStorageOptions.InactiveStateExpirationTimeout               | 7.00:00:00               | Time after which inactive jobs are removed from storage.                          |
| MySqlStorageOptions.InvisibilityTimeout                              | 00:05:00                 | Time after which a job is marked as invisible in MySQL storage.                   |
| MySqlStorageOptions.QueuePollInterval                                | 00:00:05                 | Interval between polls for new jobs in the MySQL queue.                           |
| PostgreSqlStorageOptions.InvisibilityTimeout                         | 00:05:00                 | Time after which a job is marked as invisible in PostgreSQL storage.              |
| PostgreSqlStorageOptions.QueuePollInterval                           | 00:00:05                 | Interval between polls for new jobs in the PostgreSQL queue.                      |
| PostgreSqlStorageOptions.UseRecommendedIsolationLevel                | true                     | Whether to use the recommended isolation level for PostgreSQL transactions.|
| PostgreSqlStorageOptions.UsePageLocksOnDequeue                       | true                     | Enables page locks when dequeuing jobs in PostgreSQL to improve performance.|
| PostgreSqlStorageOptions.DisableGlobalLocks                          | true                     | Disables global locks in PostgreSQL to optimize performance in multi-node environments. |


**Example**

```json title="appsettings.json"
    {
    "VirtoCommerce": {
      "Hangfire": {
          "JobStorageType": "Database",
          //Set value to false to stop processing the background jobs.
          "UseHangfireServer": true,
          "AutomaticRetryCount": 2,
          //"WorkerCount": 11,
          //"Queues": [
          //    "alpha", "beta", "default"
          //],
        "SqlServerStorageOptions": {
          "CommandBatchMaxTimeout": "00:05:00",
          "SlidingInvisibilityTimeout": "00:05:00",
          "QueuePollInterval": "00:00:00",
          "UseRecommendedIsolationLevel": true,
          "UseIgnoreDupKeyOption": true,
          "UsePageLocksOnDequeue": true,
          "DisableGlobalLocks": true,
          "EnableHeavyMigrations": true,
          "TryAutoDetectSchemaDependentOptions": false,
          "InactiveStateExpirationTimeout": "7.00:00:00"
        },
        "MySqlStorageOptions": {
          "InvisibilityTimeout": "00:05:00",
          "QueuePollInterval": "00:00:05"
        },
        "PostgreSqlStorageOptions": {
          "InvisibilityTimeout": "00:05:00",
          "QueuePollInterval": "00:00:05",
          "UseRecommendedIsolationLevel": true,
          "UsePageLocksOnDequeue": true,
          "DisableGlobalLocks": true
        }
      },
    }
    }
```

#### PlatformUI

This node manages the Platform's user interface settings, including environment-specific visual markers.

|Node                           | Default or sample value  | Description                                                                                        |
|-------------------------------|--------------------------|----------------------------------------------------------------------------------------------------|
| Enable                        | true                                                      | Determines whether admin UIs are enabled. Set to `false` for an [instance without a UI](../Getting-Started/choosing-admin-ui.md#run-a-node-without-a-ui). |
| RootApp                       | platform <br> admin-shell <br> none                       | Available from Platform 3.1092.0. The app ID of the admin UI that opens at the site root. If empty (default), the installed admin UI with the highest priority opens. `none` leaves the site root without an admin UI. See [Choosing the admin UI](../Getting-Started/choosing-admin-ui.md#choose-what-opens-at-the-site-root). |
| EnvironmentBanner.Name	      |                                                           |	Optional custom name shown in the environment banner (e.g., **Staging**, **QA**, **Test environment**). |
| EnvironmentBanner.ThemePreset |prod <br> dev <br> test <br> staging <br> demo <br> default| Defines the color theme of the environment banner. Useful for visually identifying the environment type .|

```json title="appsettings.json"
{
  "VirtoCommerce": {
    "PlatformUI": {
      "Enable": true,
      "RootApp": "",
      "EnvironmentBanner": {
        "Enable": true,
        "Name": "",
        "ThemePreset": "" // Possible values: prod, dev, test, staging, demo, default
      }
    },
  }
}
```

The **Access** node controls which accounts may enter the admin UI, independently of the permissions they hold. For how access is evaluated, see [Restrict admin UI access](../Fundamentals/Security/authorization/restrict-admin-ui-access.md).

<!--platformui-access-start-->

| Access node | Default or sample value | Description |
|-------------|-------------------------|-------------|
| AllowAdministrators | true | Lets administrator accounts enter the admin UI regardless of the other access rules. |
| RequireAnyPermission | true | Denies entry to accounts that hold no permissions. This is the default behavior. |
| AllowedAccountTypes | [] | When not empty, only accounts whose type is listed may enter the admin UI, for example `Manager` or `Administrator`. |
| AllowedPermissions | [] | When not empty, an account may enter the admin UI only if it holds at least one matching permission. |
| DeniedPermissions | [] | Accounts whose permissions match this mask are denied entry, for example `xapi:*`. |

<!--platformui-access-end-->

#### SecureSettings

This node configures the fingerprint of [secret settings](../Fundamentals/Security/secret-settings.md). It is available from Platform 3.1119.0.

| Node | Default or sample value | Description |
| --- | --- | --- |
| FingerprintEnabled | true<br>false | If set to **false**, API responses do not contain the `valueFingerprint` field. The default is **true**. |
| FingerprintKey | | The key used to calculate fingerprints. If empty, the Platform generates a key once and stores it. Set the same key on several installations to compare their fingerprints. |

**Example**

```json title="appsettings.json"
{
  "VirtoCommerce": {
    "SecureSettings": {
      "FingerprintEnabled": true,
      "FingerprintKey": ""
    }
  }
}
```

#### Settings

This node configures how Platform settings behave across the Virto Commerce Platform, including default values, enforced (forced) values, and tenant- or store-specific overrides.

| Node                          | Default or sample value | Description |
|-------------------------------|-------------------------|-------------|
| Overrides                     |  | Defines how platform settings are overridden, including enforced and default values. |
| Overrides:Force               |  | Enforces setting values with the highest priority. Forced values are always applied at runtime, override both database and UI values, and make the affected settings read-only in the Admin UI. |
| Overrides:Force:Global        |  | Defines enforced setting values that apply globally across all tenants and cannot be overridden. |
| Overrides:Force:Tenants       |  | Defines enforced setting values for specific tenants, such as individual stores, with the same priority and restrictions as global forced values. |
| Overrides:Default             |  | Defines fallback default values that are used only when no value exists in the database. Default values can be changed later from the Admin UI and do not lock the setting. |
| Overrides:Default:Global      |  | Defines default setting values that apply globally when no database value is present. |
| Overrides:Default:Tenants     |  | Defines default setting values for specific tenants, such as individual stores, when no database value is present. |



When resolving a setting value, the Platform evaluates sources in the following order (from highest to lowest priority):

1. Force – Tenant / Store.
1. Force – Global.
1. Database value.
1. Default – Tenant / Store.
1. Default – Global.
1. Module hardcoded default.

The first value found in this sequence is applied.

**Example**

```json title="appsettings.json"
{
  "VirtoCommerce": {
    "Settings": {
      "Overrides": {
        "Force": {
          "Global": {
            "Platform.SendDiagnosticData": true
          },
          "Tenants": {
            "Store": {
              "B2B-store": {
                "Frontend.Checkout.EnableFastCheckout": true
              }
            }
          }
        },
        "Default": {
          "Global": {
            "Orders.OrderAdjustInventory": true,
            "Frontend.Checkout.EnableFastCheckout": false
          },
          "Tenants": {
            "Store": {
              "B2B-store": {
                "Orders.OrderAdjustInventory": false
              }
            }
          }
        }
      }
    }
  }
}
```


**Example. Overrides:Force:Global for Google Analytics 4**

<div class="grid" markdown>

```json title="appsettings.json"
"Force": {
  "Global": {
    "GoogleAnalytics4.EnableTracking": true,
    "GoogleAnalytics4.MeasurementId": "MeasurementId-FromConfig-global",
    "GoogleAnalytics4.GtmContainerId": "GtmContainerId-FromConfig-global"
  }
}
```

![Platform UI](media/Example-settings.png)

</div>


**Example. Reset to default for Product Reviews module**

For settings that have a default override defined in configuration, the Admin UI provides a Reset to Default capability. 
The **Reset** icon is displayed when the current value of the setting differs from the resolved default value.
The Reset icon is not displayed when:

* The setting value equals the default value.
* The setting is overridden by a Force configuration (Global or Tenant/Store).

<div class="grid" markdown>

```json title="appsettings.json"
{
  "VirtoCommerce": {
    "Settings": {
      "Overrides": {
        "Default": {
          "Global": {
            "ProductReviews.Enabled": true,
            "ProductReviews.RequireModeration": true
          }
        }
      }
    }
  }
}
```

![Platform UI](media/reset-to-default.gif)

</div>





#### StaticFilesSandboxPaths

This node lists the folders with uploaded files that the Platform serves with restrictive headers. It is available from Platform 3.1119.0.

| Node | Default or sample value | Description |
| --- | --- | --- |
| StaticFilesSandboxPaths | ["/cms-content", "/assets"] | Request paths of the folders. Files from these folders are served with the `X-Content-Type-Options: nosniff` and `Content-Security-Policy: sandbox` headers, so a document opened from there does not run scripts. Images, styles, fonts and downloads work as before. |

A list in your configuration replaces the default one. If a file system provider uses a custom `PublicUrl`, add its request path and keep the default paths you use. An empty list turns the headers off.

**Example**

```json title="appsettings.json"
{
  "VirtoCommerce": {
    "StaticFilesSandboxPaths": [ "/cms-content", "/assets", "/my-files" ]
  }
}
```

!!! note
    The setting does not affect files in external storage, such as Azure Blob Storage. If the storage serves files from a domain shared with the Platform, configure the headers there.

#### Stores

This node configures default store settings and domain assignments in the Virto Commerce Platform.

| Node               | Default or sample value | Description                                                                                         |
|--------------------|-------------------------|-----------------------------------------------------------------------------------------------------|
| DefaultStore       | B2B-store               | Specifies the default store identifier to be used by the Platform.                                  |
| Domains            |                         | Allows assigning domain names to specific stores, with the option to map local domains for testing. |

**Example**

```json title="appsettings.json"
{
  "VirtoCommerce": {
    "Stores": {
      "DefaultStore": "B2B-store",
      "Domains": {
        "localhost": "B2B-store"
      }
    }
  }
}
```

#### Swagger

This node configures the Swagger documentation engine for the Virto Commerce Platform. Swagger provides an interactive UI for exploring and testing REST API endpoints.

| Node           | Default or sample value | Description                                                                                   |
|----------------|-------------------------|-----------------------------------------------------------------------------------------------|
| Enable         | true<br>false           | Controls whether Swagger is enabled, allowing access to the Swagger UI and API documentation. The default is **true**. Starting with Platform 3.1108.0, the default is **false** in Production mode. |
| RequireAuthorization | false<br>true     | Available from Platform 3.1124.0. If set to **true**, only administrators and users with the `platform:developer-tools:access` permission can open Swagger UI and the API documents. The default is **false**. |


**Example** 

```json title="appsettings.json"
{
  "VirtoCommerce": {
    "Swagger": {
      "Enable": true,
      "RequireAuthorization": true
    }
  }
}
```

When `RequireAuthorization` is **true**:

* A browser without a session is redirected from **/docs** to the sign-in page of the admin UI. Any other client without credentials gets `401`. A signed-in user without access gets `403`.
* Scripts and API client generators that read the documents have to send a bearer token, an API key or Basic credentials of an account with access.
* Customer accounts are refused, unless `Authorization:AllowApiAccessForCustomers` is **true**.

Restart the Platform after you change the value. If a CDN cached the documentation, purge **/docs** and **/apps/{appId}/docs**, for example, **/apps/platform/docs**.

#### Videos

This node configures the integration settings for accessing video-related services via the Google API and Vimeo API.

| Node         | Default or sample value | Description                                                                 |
|--------------|--------------------------|-----------------------------------------------------------------------------|
| GoogleApiKey | YOUR_GOOGLE_API_KEY      | Specifies the API key required to authenticate requests to Google video services. |
| VimeoAccessToken | YOUR_VIMEO_ACCESS_TOKEN | Specifies the access token required to authenticate requests to Vimeo video services. |

**Example**

```json title="appsettings.json"
{
  "VirtoCommerce": {
    "Videos": {
      "GoogleApiKey": "YOUR_GOOGLE_API_KEY",
      "VimeoAccessToken": "YOUR_VIMEO_ACCESS_TOKEN"
    }
  }
}
```

![Readmore](media/readmore.png){: width="25"}  [YouTube Data API Overview](https://developers.google.com/youtube/v3/getting-started)

### AI document processing  

This node configures AI-based document processing services and file upload settings in the Virto Commerce Platform.  

| Node                                   | Default or sample value                    | Description                                                                    |
|----------------------------------------|--------------------------------------------|--------------------------------------------------------------------------------|
| AI:Service                             | "OpenAI"                                   | The AI service provider. Currently, the only supported option is **"OpenAI"**. |
| AI:OpenAI                              |                                            | OpenAI-specific configuration.                                                 |
| AI:OpenAI:ModelId                      | "gpt-4o"<br>"gpt-4o-mini"                  | Specifies the OpenAI model to use.                                             |
| AI:OpenAI:ApiKey                       | "your-api-key"                             | The API key used for authentication with OpenAI.                               |
| FileUpload                             |                                            | Configuration for file uploads.                                                |
| FileUpload:Scopes                      |                                            | Array of upload scopes, each defining settings for specific file categories.   |
| FileUpload:Scopes[n]:Scope             | "purchase-request-sources"                 | Name of the file upload scope.                                                 |
| FileUpload:Scopes[n]:MaxFileSize       | 20971520                                   | Maximum file size in bytes. The sample value is **20 MB**.                     |
| FileUpload:Scopes[n]:AllowedExtensions | [".gif", ".jpeg", ".jpg", ".png", ".webp"] | Array of allowed file extensions for the specified upload scope.               |


**Example**  

```json title="appsettings.json"
{
  "AI": {
    "Service": "OpenAI",
    "OpenAI": {
      "ModelId": "gpt-4o",
      "ApiKey": "your-api-key"
    }
  },
  "FileUpload": {
    "Scopes": [
      {
        "Scope": "purchase-request-sources",
        "MaxFileSize": 20971520,
        "AllowedExtensions": [
          ".gif",
          ".jpeg",
          ".jpg",
          ".png",
          ".webp"
        ]
      }
    ]
  }
}
```


### AllowedHosts

This node lists the host names the Platform answers to. A request with another `Host` header gets `400`. Include every name the Platform is called by, also by health checks, integrations and the Frontend.

| Node | Default or sample value | Description |
| --- | --- | --- |
| AllowedHosts | "admin.example.com;*.example.com" | Host names separated by semicolons. If not set, any host is accepted. |

**Example**

```json title="appsettings.json"
"AllowedHosts": "admin.example.com;*.example.com"
```

![Readmore](media/readmore.png){: width="25"} [Host filtering in ASP.NET Core](https://learn.microsoft.com/aspnet/core/fundamentals/servers/kestrel/host-filtering)

### ApiKeyAuthentication

This optional node configures [API key authentication](../Fundamentals/Security/authentication/api-key-authentication.md).

| Node             | Default or sample value | Description |
| ---------------- | ----------------------- | ----------- |
| AllowQueryString | true                    | Accept an API key in the `api_key` query string parameter. Set to `false` to accept keys only in the `api_key` header. |

**Example**

```json title="appsettings.json"
"ApiKeyAuthentication": {
    "AllowQueryString": false
}
```

### Assets

This **required** node defines how the Virto Commerce Platform manages assets (files), including storage location, access configuration, and provider-specific settings.


| Node                              | Default or sample value             | Description                                                       |
| --------------------------------- | ----------------------------------- | ----------------------------------------------------------------  |
| Provider                          | "FileSystem"<br>"AzureBlobStorage"  | Current asset provider.                                                                                                       |


**Example**

```json title="appsettings.json"
  "Assets": {
    "Provider": "",
  }
```

#### FileSystem

Configuration used when `"Provider": "FileSystem"`.

| Node                 | Default or sample value                                            | Description                                               |
| -------------------- | ------------------------------------------------------------------ | --------------------------------------------------------- |
| Provider             | "FileSystem"                                                       | Specifies that the file system is used for asset storage. |
| FileSystem           |                                                                    | File system-based asset provider settings.                |
| FileSystem:RootPath  | "~/assets"                                                         | The root directory where assets are stored.               |
| FileSystem:PublicUrl | "[https://.../assets/](https://.../assets/)" | The public URL used to access stored assets.              |

**Example**

<!--filesystem-start-->

```json title="appsettings.json"
"Assets": {
  "Provider": "FileSystem",
  "FileSystem": {
    "RootPath": "~/assets",
    "PublicUrl": "http://.../assets/"
  }
}
```
<!--filesystem-end-->


#### AzureBlobStorage

Configuration used when `"Provider": "AzureBlobStorage"`.

| Node                                   | Default or sample value | Description                                                              |
| -------------------------------------- | ----------------------- | ------------------------------------------------------------------------ |
| Provider                               | "AzureBlobStorage"      | Specifies that Azure Blob Storage is used for asset storage.             |
| AzureBlobStorage                       |                         | Azure Blob Storage asset provider settings.                              |
| AzureBlobStorage:ConnectionString      |                         | Connection string used to connect to Azure Blob Storage.                 |
| AzureBlobStorage:CdnUrl                |                         | Optional CDN URL for serving assets with improved performance.           |

**Example**

<!--azureblobstorage-start-->

```json title="appsettings.json"
"Assets": {
  "Provider": "AzureBlobStorage",
  "AzureBlobStorage": {
    "ConnectionString": "",
    "CdnUrl": "",
  }
}
```
<!--azureblobstorage-end-->


### Auth

This setting determines Platform authentication parameters.

| Node                   | Default or sample value              | Description                                                               |
| ---------------------- | ---------------------------------    | ------------------------------------------------------------------------- |
| Authority              | https://localhost:5051/ <br> https://auth.example.com/ | The Url of the authentication server.<br>Leave empty for the mode when authorization and resource server are the same application.       |
| Audience               | "resource_server"                    | The audience for which the token is intended.                            |
| PublicCertPath         | "./certificates/virtocommerce.crt"   | The file path to the public certificate used for token validation.       |
| PrivateKeyPath         | "./certificates/virtocommerce.pfx"   | The file path to the private key used for token signing.                 |
| PrivateKeyPassword     | "virto"                              | The password for accessing the private key (if protected by a password). |
| ConnectionString       |                                      | Obsolete. The connection string of a separate security database. Starting with Platform 3.1099.0, use [ConnectionStrings:VirtoCommerce.Auth](#security-database-connection-string) instead, which takes precedence when both are set. |


**Example**

```json title="appsettings.json"
"Auth": {
    "Authority": "",
    "Audience": "resource_server",
    "PublicCertPath": "./certificates/virtocommerce.crt",
    "PrivateKeyPath": "./certificates/virtocommerce.pfx",
    "PrivateKeyPassword": "virto"
}
```

### Authentication

The Virto Commerce Platform supports the following authentication methods:  

* [Username and password](#passwordlogin): Users can authenticate using their credentials to obtain access tokens. This approach is straightforward and suitable for simple scenarios where no external identity provider is required.  

* [OpenID connect](#oidc): Clients can authenticate end-users via an authorization server. It adheres to the OpenID Connect standard, enabling integration with external identity providers like Entra ID (formerly Azure AD) for more robust identity management.  


#### PasswordLogin

This node enables authentication with username and password.

| Node      | Default or sample value   | Description  |
| ----------| ------------------------  | ------------ |
| Enabled   | true<br> false            | Always enabled by default. Setting to **false** will disable logging in with username and password.<br>Starting with Platform 3.1104.0, with **false** only administrators can authenticate API requests with Basic authentication, as on the token endpoint. |
| Priority  | 0                         | Configures the priority of the password login popup on the _Login_ page. The lowest value means the highest priority.|
| DetailedErrors | false<br> true | Reports a lockout as its own error at the token endpoint instead of a generic one. The MFA and OTP modules read this setting too, for the same reason. |


**Example**

```json title="appsettings.json"
{
  "PasswordLogin": {
    "Enabled": true
  }
}
```

#### OIDC

This node defines the settings for OpenID Connect authentication in Virto Commerce. This configuration enables integration with OIDC providers, allowing users to authenticate via external identity systems:  

<!--OIDC-start-->


| Node                             | Default or sample value                             | Description                                                                   |
|----------------------------------|-----------------------------------------------------|-------------------------------------------------------------------------------------------------|
| Enabled                          | false <br> true                                     | Enables or disables the OIDC authentication.                                          |
| AuthenticationType               | "oidc"                                              | A unique identifier for the authentication method.                                              |
| AuthenticationCaption            | "OpenID Connect"                                    | A user-friendly name for the authentication method.                                             |
| AllowCreateNewUser               | true <br> false                                     | Allows creating new users upon successful authentication.                           |
| DefaultUserType                  | "Manager"                                           | Specifies the user type of newly created users.                                                |
| DefaultUserRoles                 | []                                                  | List of roles assigned to newly created users.                                                 |
| UserNameClaimType                | "name"                                              | Claim type used to retrieve the username.                                                      |
| EmailClaimType                   | "email"                                             | Claim type used to retrieve the email address.                                                 |
| HasLoginForm                     | true <br> false                                     | Displays a dedicated login form for this authentication method.                                |
| Priority                         | 1                                                   | Specifies the sorting order of the authentication method.                                      |
| LogoUrl                          | null                                                | URL of the logo for the OpenID Connect authentication provider.                                |
| Authority                        | "https://localhost:5001"                            | Base URL of the OIDC provider (identity server).                                               |
| ClientId                         | "your-client-id"                                    | Client identifier issued by the OIDC provider.                                                 |
| ClientSecret                     | "your-client-secret"                                | Confidential client secret issued by the OIDC provider.                                        |
| Scope                            | ["openid", "profile", "email"]                      | List of scopes requested from the OIDC provider.                                               |
| ResponseMode                     | "form_post"                                         | Determines how the authorization response is returned.                                         |
| ResponseType                     | "id_token"                                          | Specifies the type of response expected from the OIDC provider.                                |
| GetClaimsFromUserInfoEndpoint    | false <br> true                                     | Enables retrieval of additional claims from the user info endpoint.                            |
| CallbackPath                     | "/signin-oidc"                                      | Path for redirection after successful authentication.                                          |
| SignedOutCallbackPath            | "/signout-callback-oidc"                            | Path for redirection after successful logout.                                                  |


=== "Google"  

    ```json title="appsettings.json"
    "oidc": {
        "Enabled": true,
        "AuthenticationType": "google",
        "AuthenticationCaption": "Google",
        "Authority": "https://accounts.google.com",
        "ClientId": "your-client-id",
        "ClientSecret": "your-client-secret",
        "UserNameClaimType": "email"
    }
    ```

    !!! note
        If you are using a single provider, you may not enter values for the callback paths. The system will use the default values.



=== "Microsoft"  

    ```json title="appsettings.json"
    "oidc": {
        "Enabled": true,
        "AuthenticationType": "microsoft",
        "AuthenticationCaption": "Microsoft",
        "Authority": "https://login.microsoftonline.com/your-tenant-id/v2.0",
        "ClientId": "your-application-id",
        "UserNameClaimType": "preferred_username"
    }
    ```

    !!! note
        If you are using a single provider, you may not enter values for the callback paths. The system will use the default values.

=== "Virto Commerce"  

    ```json title="appsettings.json"
    "oidc": {
        "Enabled": true,
        "AuthenticationType": "virto",
        "AuthenticationCaption": "Virto Commerce",
        "Authority": "https://localhost:5001",
        "ClientId": "your-client-id",
        "ClientSecret": "your-client-secret",
        "ResponseMode": "query",
        "ResponseType": "code",
        "GetClaimsFromUserInfoEndpoint": true
    }
    ```

    !!! note
        If you are using a single provider, you may not enter values for the callback paths. The system will use the default values.


=== "Multiple providers"  

    ```json title="appsettings.json"
    "oidc": [
      {
        "Enabled": true,
        "AuthenticationType": "virto",
        "AuthenticationCaption": "Virto Commerce",
        "Authority": "https://localhost:5001",
        "ClientId": "your-client-id",
        "ClientSecret": "your-client-secret",
        "CallbackPath": "/signin-virto",
        "SignedOutCallbackPath": "/signout-virto"
      },
      {
        "Enabled": true,
        "AuthenticationType": "google",
        "AuthenticationCaption": "Google",
        "Authority": "https://accounts.google.com",
        "ClientId": "your-client-id",
        "ClientSecret": "your-client-secret",
        "UserNameClaimType": "email",
        "CallbackPath": "/signin-google",
        "SignedOutCallbackPath": "/signout-google"
      },
      {
        "Enabled": true,
        "AuthenticationType": "microsoft",
        "AuthenticationCaption": "Microsoft",
        "Authority": "https://login.microsoftonline.com/your-tenant-id/v2.0",
        "ClientId": "your-application-id",
        "UserNameClaimType": "preferred_username",
        "CallbackPath": "/signin-microsoft",
        "SignedOutCallbackPath": "/signout-microsoft"
      }
    ]
    ```

    !!! note
        If using multiple providers, make sure you use unique authentication types and callback paths for each.

<!--OIDC-end-->



##### AzureAd

This node is used for authentication with Azure Active Directory. 

![Readmore](media/readmore.png){: width="25"}  [How to enable authentication with Azure Active Directory](../Fundamentals/Security/extensions/adding-azure-as-sso-provider.md)

| Node                  | Default or sample value                          | Description                                   |
| --------------------- | -------------------------------------------------| --------------------------------------------- |
| Enabled               | false<br> true                                   | Enables authentication with Azure Active Directory. By default, this value is **false**, i.e. authentication is disabled.|
| UsePreferredUsername  | false <br> true                                  | If set to **true**, the system will check the **preferred_username** in case the **upn** claim returns empty.|
| Priority              | 0 <br> 1...                                      | Configures the priority of the Azure Active Directory login popup on the Login page. The lowest value means the highest priority. |
| AuthenticationType    | "AzureAD"                                        | Provides the authentication scheme. Must always have the **AzureAD** value set.                           |
| AuthenticationCaption | "Azure Active Directory"                         | Sets a human-readable caption for the Azure AD authentication provider. Visible on the **Sign In** page.  |
| ApplicationId         | | The ID of the Virto Commerce Platform application registered in Azure Active Directory. You can find it in the Azure control panel through **Azure Active Directory --> App registrations --> (platform app) --> Application ID**. |
| TenantId              |      | The ID of the Azure AD domain that will be used for authentication. You can find it in the Azure control panel through **Azure Active Directory --> Properties --> Directory ID**.  |
| AzureAdInstance       | https://login.microsoftonline.com/               | Url of the Azure AD endpoint used for authentication.                                            |
| DefaultUserType       | "Manager"<br>"Customer"                          | Default user type for new users created upon first sign-in by Azure AD accounts.                 |
| DefaultUserRoles      | "Order manager"<br>"Store manager"               | Default user roles assigned to new users created upon first sign-in by Azure AD accounts.        |
| MetadataAddress       |                                                  | An optional setting that enables the discovery endpoint for obtaining metadata. Must be set only when your app has custom signing keys.<br> If your app has custom signing keys as a result of using the claim mapping feature, you should append the `appid` query parameter containing the app ID in order to get a `jwks_uri` pointing to your app's signing key information.<br> For example, [https://login.microsoftonline.com/{tenant}/v2.0/.well-known/openid-configuration?appid=6731de76-14a6-49ae-97bc-6eba6914391e](https://login.microsoftonline.com/%7Btenant%7D/v2.0/.well-known/openid-configuration?appid=6731de76-14a6-49ae-97bc-6eba6914391e) contains a `jwks_uri` of [https://login.microsoftonline.com/{tenant}/discovery/v2.0/keys?appid=6731de76-14a6-49ae-97bc-6eba6914391e](https://login.microsoftonline.com/%7Btenant%7D/discovery/v2.0/keys?appid=6731de76-14a6-49ae-97bc-6eba6914391e). |


**Example**

Example settings for the `AzureAD` section:

```json title="appsettings.json"
"AzureAd": {
		"Enabled": true,
		"AuthenticationType": "AzureAD",
		"AuthenticationCaption": "Azure Active Directory",
		"ApplicationId": "b6d8dc6a-6ddd-4497-ad55-d65f91ca7f50",
		"TenantId": "fe353e8f-5f08-43b4-89d1-f4acec93df33",
		"AzureAdInstance": "https://login.microsoftonline.com/",
		"DefaultUserType": "Manager",
		"UsePreferredUsername": false,
		"Priority": 0
	},
```

##### Google

This node is used for authentication with Google OAuth 2.0 via the [Google SSO module](https://github.com/VirtoCommerce/vc-module-google-sso).


| Node                   | Default or sample value   | Description                                                                                                       |
| ---------------------- | --------------------------| ----------------------------------------------------------------------------------------------------------------- |
| Enabled                | false<br> true            | Enables authentication with Google OAuth 2.0.<br>By default, this value is **false**, i.e., authentication is disabled. |
| ApplicationId          |         | The Client ID of the Google OAuth 2.0 application.<br> You can find it in the **Google Cloud Console** under **APIs & Services** → **Credentials**. |
| Secret                 |     | The Client Secret of the Google OAuth 2.0 application. You can find it in the **Google Cloud Console** under **APIs & Services** → **Credentials**. |

**Example**

<!--google-start-->

```json title="appsettings.json"

"GoogleSSO": {
  "Enabled": true,
  "ApplicationId": "<your Client ID>",
  "Secret": "<your Client Secret>"
  }
```

<!--google-end-->

![Readmore](media/readmore.png){: width="25"}  [How to enable authentication with Google OAuth 2.0 in the Platform](../Fundamentals/Security/extensions/adding-google-as-sso-provider.md)

![Readmore](media/readmore.png){: width="25"}  [How to enable authentication with Google OAuth 2.0 on the Frontend](/storefront/developer-guide/latest/authentication/adding-google-as-sso-provider)


### Authorization

This configuration node defines authorization settings for the system.

| Node                      | Default or sample value   | Description                                                                                               |
| ------------------------- | ------------------------- | --------------------------------------------------------------------------------------------------------- |
| ReturnPasswordHash        | true<br> false        | Obsolete and ignored starting with Platform 3.1111.0 (Stable 16: 3.1076.27). The API never returns the password hash or security stamp of a user.<br>In earlier versions, if set to **true**, the password hash is returned; if set to **false**, it's not returned. |
| RefreshTokenLifeTime     | "30.00:00:00"            | The time span specifying the lifetime of a refresh token.<br>A refresh token is used to obtain a new access token without re-entering the user's credentials. <br>The default is 30 days. |
| AccessTokenLifeTime      | "00:30:00"               | The time span specifying the lifetime of an access token.<br>An access token is used to access protected resources.<br>The default is 30 minutes. |
| LimitedCookiePermissions | "platform:asset:read;platform:export;..." | A semicolon-separated list of permissions that define the limited cookie permissions for the user. These permissions determine what actions the user can perform when using cookies for authentication. |
| AllowApiAccessForCustomers| true<br>false         | A boolean setting that controls whether API access is allowed for customers.<br>If set to **false**, customers are not allowed to access the API; if set to **true**, they are granted API access. |
| EnablePersistentStorageTokenValidation | true<br>false | A boolean setting that enables validation of access tokens against the persistent token store on every request.<br>If set to **true**, tokens revoked in the database (for example, after a password change, password reset, lockout, or explicit session termination) stop working immediately on all browsers and devices. If set to **false**, revoked tokens remain valid until their natural expiration. |
| SecurityStampValidationInterval | "00:05:00" | The time span between revalidations of a signed-in application cookie against the user's security stamp.<br>A shorter interval rejects a stale or replayed cookie sooner. If set to **00:00:00**, the cookie is validated on every request. The default is 5 minutes. |
| CookieExpireTimeSpan | "01:00:00" | The time span specifying the lifetime of the application authentication cookie.<br>The default is 60 minutes. Starting with Platform 3.1108.0, the default is 15 minutes in Production mode and 12 hours in Development mode. See [Production and Development modes](../Getting-Started/production-and-development-modes.md). |
| CookieSlidingExpiration | true<br>false | A boolean setting that renews the cookie lifetime on user activity, up to the bounded maximum.<br>If set to **true**, the lifetime is extended while the user stays active; if set to **false**, the cookie expires at a fixed time. |
| Resources | ["https://your-app.example.com/some/endpoint"] | An array of URIs declared as OAuth-protected resources, so an OAuth client can be scoped to one of them. Append to this array rather than replacing it when more than one module declares a resource, for example the UCP module's MCP endpoint. |
| OAuthLoginPath | "/oauth/authorize" | The local path of the front-end page that signs the user in during an OAuth authorization request, for example the storefront's sign-in page. The Platform redirects to this path on the host the request arrived on. Used on every host that **OAuthLoginPaths** does not list.<br>If not set (the default), the built-in Platform login page is used. |
| OAuthLoginPaths | [ { "Host": "admin.example.com" } ] | A list of hosts with their own sign-in page, for a Platform that serves several front-ends, such as a storefront on its own host and the back office on the Platform host.<br>Each item has a **Host** and an optional **Path**. A host without a **Path** uses the built-in Platform login page. Hosts are matched ignoring case and the port.<br>Available from Platform 3.1096.0. |
| ClientRegistration:ClientIdMetadataDocuments:Enabled | true<br>false | Lets an OAuth client, such as an AI agent, register itself with a client ID metadata document. The client ID is the HTTPS URL of the document.<br>The default is **true**. Available from Platform 3.1100.0, as are the other **ClientRegistration** settings. |
| ClientRegistration:ClientIdMetadataDocuments:AllowedHosts | ["claude.ai", "*.example.com"] | Hosts whose metadata documents are accepted. If empty (the default), any public host is accepted. |
| ClientRegistration:ClientIdMetadataDocuments:MaxCacheLifetime | "01:00:00" | The longest time a valid document is cached. |
| ClientRegistration:ClientIdMetadataDocuments:MinCacheLifetime | "00:05:00" | The shortest time a valid document is cached. |
| ClientRegistration:ClientIdMetadataDocuments:Timeout | "00:00:05" | The time limit for fetching a document. |
| ClientRegistration:ClientIdMetadataDocuments:MaxDocumentSize | 5120 | The largest accepted size of a document, in bytes. |
| ClientRegistration:ClientIdMetadataDocuments:AllowLoopbackInDevelopment | true<br>false | Lets the Platform fetch documents from localhost. Works only in the Development environment. The default is **false**. |
| ClientRegistration:DynamicRegistration:Enabled | true<br>false | Turns on dynamic client registration (RFC 7591) at **/connect/register**. Anyone can register a client this way.<br>The default is **false**. |

**Example**

```json title="appsettings.json"
"Authorization": {
  "ReturnPasswordHash": true,
  "RefreshTokenLifeTime": "30.00:00:00",
  "AccessTokenLifeTime": "00:30:00",
  "LimitedCookiePermissions": "platform:asset:read;platform:export;content:read;platform:asset:create;licensing:issue;export:download",
  "AllowApiAccessForCustomers": false,
  "EnablePersistentStorageTokenValidation": true,
  "SecurityStampValidationInterval": "00:05:00",
  "CookieExpireTimeSpan": "01:00:00",
  "CookieSlidingExpiration": true,
  "Resources": ["https://your-app.example.com/some/endpoint"],
  "OAuthLoginPath": "/oauth/authorize",
  "OAuthLoginPaths": [ { "Host": "admin.example.com" } ],
  "ClientRegistration": {
    "ClientIdMetadataDocuments": {
      "Enabled": true,
      "AllowedHosts": [ "claude.ai" ]
    },
    "DynamicRegistration": {
      "Enabled": false
    }
  }
}
```

In this example, an OAuth sign-in that starts on the storefront host goes to the storefront page `/oauth/authorize`, while a sign-in on `admin.example.com`, for example an AI agent connecting to the back-office MCP endpoint `/admin/mcp`, uses the built-in Platform login page.

To set the list with environment variables, use one index per host:

```
Authorization__OAuthLoginPaths__0__Host=admin.example.com
Authorization__OAuthLoginPaths__0__Path=/signin
```

![Readmore](media/readmore.png){: width="25"} [OAuth sign-in and consent](../Fundamentals/Security/authentication/oauth-sign-in-and-consent.md)

### BackgroundJobs

<!--backgroundjobs-start-->
This configuration node selects and tunes the background-processing engine. The `Provider` key selects the active engine behind the background job API, Map/Reduce, and platform recurring jobs.

| Node | Default or sample value | Description |
| ------------------------- | ------------------------- | --------------------------------------------------------------------------------------------------------- |
| Provider | "Hangfire" | The active engine: **Hangfire**, **RabbitMQ**, or **InMemory**. |
| Mode | "Both" | The instance role: **Producer** (enqueue only), **Worker** (process only), or **Both**. |
| EnableLegacyHangfire | true<br>false | Keeps Hangfire initialized even under another engine, so modules that call Hangfire directly keep working.<br>Set to **false** for a Hangfire-free deployment. |
| DefaultQueue | "default" | The queue used when a job does not specify one. |
| MaxRetryAttempts | 3 | The number of retry attempts before a job is dead-lettered. |

**Example**

```json title="appsettings.json"
"BackgroundJobs": {
  "Provider": "Hangfire",
  "Mode": "Both",
  "EnableLegacyHangfire": true,
  "DefaultQueue": "default",
  "MaxRetryAttempts": 3
}
```
<!--backgroundjobs-end-->

![Readmore](media/readmore.png){: width="25"} [Background Jobs](../Fundamentals/Background-Jobs/overview.md)

### AzureAppConfiguration

This configuration node integrates [Azure App Configuration](https://learn.microsoft.com/en-us/azure/azure-app-configuration/overview) as a centralized, cloud-managed configuration source for the Virto Commerce Platform. Once enabled, all platform modules automatically gain access to settings stored in Azure App Configuration without any code changes.

| Node                      | Default or sample value                   | Description                                                                                               |
| ------------------------- | ----------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| Enabled                   | true<br>false                             | Enables or disables the Azure App Configuration module.                                                   |
| ConnectionString          |                                           | Azure App Configuration connection string. Takes priority over **Endpoint** if both are specified.        |
| Endpoint                  |                                           | Azure App Configuration endpoint URI for Managed Identity authentication (e.g., `https://myconfig.azconfig.io`). |
| SentinelKey               | Sentinel                                  | Key name used to trigger configuration refresh. When its value changes in Azure, all configuration entries are reloaded without application restart. |
| RefreshInterval           | 00:00:30                                  | How often the module polls Azure App Configuration for changes. Format: `hh:mm:ss`.                      |
| KeyPrefix                 |                                           | Filters keys by prefix and trims the prefix from loaded keys, scoping configuration to your application.  |

**Example**

```json title="appsettings.json"
"AzureAppConfiguration": {
  "Endpoint": "https://myconfig.azconfig.io",
  "SentinelKey": "Sentinel",
  "RefreshInterval": "00:02:00",
  "KeyPrefix": "VirtoCommerce:",
  "Enabled": true
}
```

An alternative connection string authentication method is also supported:

```json title="appsettings.json"
"AzureAppConfiguration": {
  "ConnectionString": "Endpoint=https://<your-resource>.azconfig.io;Id=<id>;Secret=<secret>"
}
```

!!! note
    A legacy connection string key `ConnectionStrings:AzureAppConfigurationConnectionString` is also supported for backward compatibility.

### Caching
This node manages caching configuration.

<!--caching-start-->

| Node                      | Default or sample value                   | Description  |
| ------------------------- | ----------------------------------------- | ------------ |
| Redis                     |                                           | Redis configuration. Includes the message channel to use and the number of retries. |
| CacheEnabled              | true<br>false                             | Cache entries are retained based on the expiration settings, if **true**.<br>Disables caching of application data for the entire application, if **false**.<br> Used when **ConnectionStrings:RedisConnectionString** is not specified. |
| CacheSlidingExpiration    | "0:15:00"                                 | The cache entry will expire if it is not accessed for a specified amount of time.<br>Used when **CacheAbsoluteExpiration** is not defined.|
| CacheAbsoluteExpiration   | "0:5:00"                                  | The cache entry will expire after a specified amount of time. <br>Used when **RedisConnectionString** is not specified.|


**Examples**

``` json title="appsettings.json"
 "Caching": {
       "CacheEnabled": true, 
       "CacheSlidingExpiration": "0:15:00", 
       //"CacheAbsoluteExpiration": "0:15:00"
    }
```

```json title="appsettings.json"
"Redis": {
"ChannelName": "VirtoCommerceChannel",
"BusRetryCount": 3
} 
```

<!--caching-end-->


### Content

The node is a **required** setting for configuring static content management.

It defines the content provider, storage settings, and public URLs for static resources.

| Node                                | Default or sample value            | Description                                                                                               |
| ----------------------------------- | ----------------------------------- | --------------------------------------------------------------------------------------------------------- |
| Provider                            | "FileSystem"                        | The current content (file) provider. Supported values are **FileSystem** and **AzureBlobStorage**.         |
| FileSystem                          |                                     | Configuration for the file system-based content provider. This provider is used by default unless **AzureBlobStorage** is specified. |
| FileSystem:RootPath                 | "~/cms-content"                     | The root path where content files are stored in the file system.                                          |
| FileSystem:PublicUrl                | "https://localhost:5001/cms-content/" | The public URL for accessing content files stored in the file system.                                    |
| AzureBlobStorage                    |                                     | Configuration for the Azure Blob Storage content provider, activated when the **Provider** is set to **AzureBlobStorage**. |
| AzureBlobStorage:ConnectionString   |                                     | The connection string for connecting to Azure Blob Storage.                                               |
| AzureBlobStorage:CdnUrl             |                                     | An optional CDN (Content Delivery Network) URL for serving content from Azure Blob Storage.               |
| AzureBlobStorage:RootPath           | "cms"                               | The root path within the Azure Blob Storage container where content files are stored.                     |


**Examples**

=== "FileSystem"

    ```json title="appsettings.json"
    "Content": {
      "Provider": "FileSystem",
      "FileSystem": {
        "RootPath": "~/cms-content",
        "PublicUrl": "http://localhost:10645/cms-content/"
      },
    }
    ```

=== "AzureBlobStorage"

    ```json title="appsettings.json"
    "Content": {
      "Provider": "AzureBlobStorage",
      "AzureBlobStorage": {
        "ConnectionString": "",
        "CdnUrl": ""
      },
    }
    ```


### Crud

This configuration node defines settings for the CRUD operations within the system.

| Node            | Default or sample value | Description                                                                                                   |
| --------------- | ----------------------- | ------------------------------------------------------------------------------------------------------------- |
| MaxResultWindow | 2147483647              | The maximum value for the combination of **skip** and **take** parameters in search requests. By setting this value to **2147483647**, there are no specific limits on the number of records that can be retrieved in a single search request. This effectively allows retrieving a large number of records in a single query. |

**Example**

```json title="appsettings.json"
"Crud": {
    "MaxResultWindow": 2147483647
}
```


### DataProtection

This configuration node configures lifetimes for security tokens that are issued by the Platform like password reset.

| Node                         | Default or sample value                    | Description                                         |
| ---------------------------- | ---------------------------------|---------------------------------------------------- |
| DataProtection.TokenLifespan | "1.00:00:00" - Defaults to 1 day | The amount of time a generated token remains valid. |

**Example**

```json title="appsettings.json"
"DataProtection": {
		"TokenLifespan": "24:00:00",		
	},
```

### DatabaseProvider

The node specifies the type of database management system (DBMS) that the Virto Commerce Platform will use to store and manage its data. 

| Node               | Default or sample values                                  | Description                                                          |
| ------------------ | ------------------------------------------------- | ---------------------------------------------------------------------------- |
| DatabaseProvider   | SqlServer (default)<br>MySql<br>PostgreSql       | Specifies the type of database management system (DBMS) that the Virto Commerce Platform will use to store and manage data.    |


**Example**

```json title="appsettings.json"
"DatabaseProvider": "SqlServer"
```

### DefaultMainMenuState

This node configures the default state of the main menu in the Virto Commerce Platform. It specifies which menu items are shown, their order, and if they are marked as favorites.

| Node            | Default or sample value | Description                                                                                           |
|-----------------|-------------------------|-------------------------------------------------------------------------------------------------------|
| items[].path    | "browse/store"          | The path for a specific menu item. Each path corresponds to a different module or area in the Platform.|
| items[].isFavorite | true                 | Indicates whether the menu item is marked as a favorite, making it easily accessible.                  |
| items[].order   | 0                       | Specifies the order in which the menu item appears. Lower numbers appear earlier in the menu list.     |

**Example**

```json title="appsettings.json"
{
  "VirtoCommerce": {
    "DefaultMainMenuState": {
      "items": [
        {
          "path": "browse/store",
          "isFavorite": true,
          "order": 0
        },
        {
          "path": "browse/catalog",
          "isFavorite": true,
          "order": 1
        },
        {
          "path": "browse/pricing",
          "isFavorite": true,
          "order": 2
        },
        {
          "path": "browse/Inventory",
          "isFavorite": true,
          "order": 3
        },
        {
          "path": "browse/orders",
          "isFavorite": true,
          "order": 4
        },
        {
          "path": "browse/member",
          "isFavorite": true,
          "order": 5
        },
        {
          "path": "browse/marketing",
          "isFavorite": true,
          "order": 6
        },
        {
          "path": "browse/assets",
          "isFavorite": true,
          "order": 7
        },
        {
          "path": "browse/content",
          "isFavorite": true,
          "order": 8
        }
      ]
    }
  }
}
```


### EnvironmentsCompare

This node configures the Environments Comparison feature in the Virto Commerce Platform. It defines the current environment and specifies which remote environments can be compared against it, including their access endpoints and authentication details.

| Node                          | Default or sample value     | Description                                                   |
| ----------------------------- | --------------------------- | --------------------------------------------------------------- |
| CurrentEnvironmentName        | `"Production"`              | Logical name of the current environment. This value is used as a reference point when comparing settings with other environments.|
| ComparableEnvironments        | –                           | List of environments that can be compared with the current environment. |
| ComparableEnvironments:Name   | `"QA"`                      | A descriptive name for the comparable environment (for example, QA, Staging, or Development).                       |
| ComparableEnvironments:Url    | `"https://qa.mydomain.com"` | Base URL of the remote environment. Must be accessible from the current environment over HTTP or HTTPS.             |
| ComparableEnvironments:ApiKey | –                           | API key used to authenticate requests to the remote environment. The key must belong to a user with environments-compare:read permission. |

**Example**

```json title="appsettings.json"
{
  "EnvironmentsCompare": {
    "CurrentEnvironmentName": "Production",
    "ComparableEnvironments": [
      {
        "Name": "QA",
        "Url": "https://qa.mydomain.com",
        "ApiKey": "a4a86441-cabb-4a60-af90-9c6ebe11a401"
      },
      {
        "Name": "Development",
        "Url": "https://dev.mydomain.com",
        "ApiKey": "a4a86441-cabb-4a60-af90-9c6ebe11a401"
      }
    ]
  }
}
```


### ExternalModules

This node configures the settings for external modules in the Virto Commerce Platform.

| Node                  | Default or sample value  | Description                                                                                   |
|-----------------------|--------------------------|-----------------------------------------------------------------------------------------------|
| IncludePrerelease     | false                    | Determines whether to include prerelease versions of modules during updates and installations. |
| ModulesManifestUrl    | "https://raw.githubusercontent.com/VirtoCommerce/vc-modules/master/modules_v3.json" | Specifies the URL where the module manifest is located.     |
| AuthorizationToken    |                          | Token used for authorization to access module sources, if needed.                             |
| AutoInstallModuleBundles | ["commerce"]          | Lists the module bundles that will be automatically installed upon Platform setup.            |

**Example**

```json title="appsettings.json"
{
  "VirtoCommerce": {
    "ExternalModules": {
      "IncludePrerelease": false,
      "ModulesManifestUrl": "https://raw.githubusercontent.com/VirtoCommerce/vc-modules/master/modules_v3.json",
      "AuthorizationToken": "",
      "AutoInstallModuleBundles": [
        "commerce"
      ]
    }
  }
}
```

### FileUpload

This node configures file upload settings, including storage location, upload scopes, file size limits, allowed file types, and anonymous upload permissions.

| Node                        | Default or sample value                                                                 | Description |
|-----------------------------|-------------------------------------------------------------------------------------------|-------------|
| RootPath                    | `"upload"`                                                                               | The root directory where uploaded files are stored. |
| Scopes                      |                                                                                           | Specifies upload scopes, each with its own settings such as file size limits, allowed extensions, and permissions. |
| Scopes.Scope                | `"quote-attachments"` <br> `"organization-logos"` <br> `"product-configuration"` <br> `"purchase-request-sources"` <br> `"return-attachments"`      | Identifies the upload scope. Supported scopes include quote attachments, organization logos, product configuration, purchase request sources, and return attachments. |
| Scopes.MaxFileSize          | `10485760`                                                                               | Sets the maximum file size (in bytes) allowed for uploads within this scope. |
| Scopes.AllowedExtensions    | `[".jpg", ".jpeg", ".png", ".gif", ".pdf", ".doc", ".docx", ".xls", ".xlsx", ".txt"]` | Defines the allowed file extensions for uploads within this scope. Supported extensions include image (`.jpg`, `.jpeg`, `.png`, `.gif`), document (`.pdf`, `.doc`, `.docx`, `.txt`), and spreadsheet (`.xls`, `.xlsx`) formats. |
| Scopes.AllowAnonymousUpload | `true` <br> `false`                                                                      | Indicates whether anonymous uploads are permitted for this scope. |


**Example**

=== "Quote upload"
    ```json title="appsettings.json"
    {
      "FileUpload": {
        "RootPath": "attachments",
        "Scopes": [
          {
            "Scope": "quote-attachments",
            "MaxFileSize": 123,
            "AllowedExtensions": [".jpg", ".pdf", ".png", ".txt"],
            "AllowAnonymousUpload": true
          }
        ]
      }
    }
    ```

=== "Organization logo upload"
    ```json title="appsettings.json"
    {
      "FileUpload": {
        "RootPath": "attachments",
        "Scopes": [
          {
            "Scope": "organization-logos",
            "MaxFileSize": 5000000,
            "AllowedExtensions": [".jpg", ".png"],
            "AllowAnonymousUpload": false
          }
        ]
      }
    }
    ```

=== "Product configuration upload"
    ```json title="appsettings.json"
    {
      "FileUpload": {
        "RootPath": "upload",
        "Scopes": [
          {
            "Scope": "product-configuration",
            "MaxFileSize": 10485760,
            "AllowedExtensions": [
              ".jpg",
              ".jpeg",
              ".png",
              ".gif",
              ".pdf",
              ".doc",
              ".docx",
              ".xls",
              ".xlsx",
              ".txt"
            ],
            "AllowAnonymousUpload": true
          }
        ]
      }
    }
    ```

=== "Return attachment upload"
    ```json title="appsettings.json"
    {
      "FileUpload": {
        "RootPath": "attachments",
        "Scopes": [
          {
            "Scope": "return-attachments",
            "MaxFileSize": 5242880,
            "AllowedExtensions": [".jpg", ".jpeg", ".png", ".webp", ".pdf"]
          }
        ]
      }
    }
    ```


### ForwardedHeaders

This node lists the reverse proxies whose forwarded headers the Platform trusts. It is available from Platform 3.1116.0 and works when the `ASPNETCORE_FORWARDEDHEADERS_ENABLED` environment variable is `true`.

| Node | Default or sample value | Description |
| --- | --- | --- |
| KnownProxies | ["10.0.0.4"] | IP addresses of the trusted proxies. |
| KnownIPNetworks | ["10.0.0.0/16"] | Networks of the trusted proxies in CIDR notation. |

The Platform applies the `X-Forwarded-For`, `X-Forwarded-Proto` and `X-Forwarded-Host` headers only to requests from the listed addresses. Both lists are empty by default. We recommend listing the proxies in every environment that uses this variable. The Platform does not start if an address or a network is not valid.

!!! warning
    List the addresses from which the proxies connect to the Platform. If a proxy is missing, the Platform ignores the original scheme and host of its requests, which can cause endless HTTPS redirects and make the Backoffice unavailable. If the proxy address can change, list its network.

**Example**

```json title="appsettings.json"
"ForwardedHeaders": {
  "KnownProxies": [ "10.0.0.4" ],
  "KnownIPNetworks": [ "10.0.0.0/16" ]
}
```

### FrontendSecurity

This node configures frontend security settings.

|Node                       | Default or sample value  | Description                                                     |
|---------------------------|--------------------------|-----------------------------------------------------------------|
|OrganizationMaintainerRole | Organization maintainer | The role that defines permissions for organization maintainers. |
|InputValidation:NameValidationPattern | `^[\p{L}\p{M}\s'\-\.]+$` | The regular expression for names of people. Set to an empty string to turn the check off. |
|InputValidation:OrganizationNameValidationPattern | `^[\p{L}\p{M}\p{N}\s'\-\.&#/,()]+$` | The regular expression for organization names. Set to an empty string to turn the check off. |
|InputValidation:EnableNoHtmlTagsValidation | true<br>false | Rejects HTML tags in text fields, such as the user name, phones and address fields. The default is **true**. |
|InputValidation:EnableScriptInjectionValidation | true<br>false | Rejects script patterns in the description. The default is **true**. |
|InputValidation:MaxAddressesPerRequest | 100 | Available from Profile Experience API 3.1035.0. The maximum number of addresses in one `updateMemberAddresses`, `updateContact`, `updateOrganization` or `requestRegistration` request. Set to **0** to turn the limit off. |
|InputValidation:MaxAddressesPerMember | 1000 | Available from Profile Experience API 3.1035.0. The maximum number of addresses that `updateMemberAddresses` can store for one contact or organization. Set to **0** to turn the limit off. |

**Example**

```json title="appsettings.json"
"FrontendSecurity": {
    "OrganizationMaintainerRole": "Organization maintainer",
    "InputValidation": {
      "MaxAddressesPerRequest": 100,
      "MaxAddressesPerMember": 1000
    }
}
```

![Readmore](media/readmore.png){: width="25"} [Address limits in xProfile](../GraphQL-Storefront-API-Reference-xAPI/Profile/overview.md#input-validation)



### IdentityOptions

This configuration node configures the ASP.NET Core Identity system. 

<!--security-start-->

![Readmore](media/readmore.png){: width="25"}  [Identity Configuration](https://github.com/dotnet/AspNetCore.Docs/blob/master/aspnetcore/security/authentication/identity-configuration.md#configure-aspnet-core-identity)

| Node                                      | Default or sample value   | Description                                                              |
| ----------------------------------------- | ------------------------  | ------------------------------------------------------------------------ |
| Password                                  |                     | Configuration settings related to user password requirements.                                              |
| Password:RequiredLength                   | 8                   | The minimum required length for user passwords.                                                                        |
| Password:RequireDigit                     | false               | Indicates whether a digit is required in user passwords.                                                               |
| Password:RequireNonAlphanumeric           | false               | Indicates whether a non-alphanumeric character is required in user passwords.                                          |
| Password:RepeatedResetPasswordTimeLimit   | "0:01:0"            | The time span within which a user cannot repeatedly reset their password.                                              |
| Password:PasswordHistory                  | 0                   | The number of previous passwords a user cannot reuse. Set to 0 to turn the check off. Starting with Platform 3.1108.0, the default is 4 in Production mode. |
| Password:ResetPasswordBaseUrl             | "https://admin.example.com" | Available from Platform 3.1116.0. The public address of the Platform used in the links of password reset emails. An absolute `http` or `https` address, with an optional path and without a query or fragment. If empty, the Platform detects the address and writes a warning to the log. The Platform does not start if the address is not valid. |
| User                                      |                     | Configuration settings related to user accounts.                                                                |
| User:MaxPasswordAge                       | 90                  | Defines the maximum number of days a user can use the same password before being required to change it.<br> Set to 0 to disable the password expiration policy.       |
| User:RequireUniqueEmail                   | true                | Indicates whether each user must have a unique email address.                                                          |
| User:RemindPasswordExpiryInDay            | 7                   | The number of days before the password expiration date when the system will start reminding users to change their password. |
| Lockout                                   |                     | Configuration settings related to account lockout.                                                          |
| Lockout:DefaultLockoutTimeSpan            | "0:15:0"            | The default duration for which an account is locked out after the specified number of unsuccessful login attempts.  |
| Lockout:MaxFailedAccessAttempts           | 5                   | The number of failed sign-in attempts after which an account is locked out. Failures at the token endpoint, at `api/platform/security/login`, and, starting with Platform 3.1104.0, with Basic authentication count toward this limit. See [Lockout after failed sign-in attempts](../Fundamentals/Security/passwords-management.md#managing-lockout-rules-after-failed-login-attempts). |
| Lockout:AutoAccountsLockoutJobEnabled     | false               | Turns on a daily job that locks accounts with no interactive sign-in for **Lockout:LockoutMaximumDaysFromLastLogin** days. Starting with Platform 3.1108.0, the default is **true** in Production mode. |
| Lockout:LockoutMaximumDaysFromLastLogin   | 365                 | The number of days without an interactive sign-in after which the daily job locks an account. Starting with Platform 3.1108.0, the default is 90 in Production mode. |


**Example**

```json title="appsettings.json"
"IdentityOptions": {
    "Password": {
      "RequiredLength": 8,
      "RequireDigit": false,
      "RequireNonAlphanumeric": false,
      "RepeatedResetPasswordTimeLimit": "0:01:0",
      "ResetPasswordBaseUrl": "https://admin.example.com"
    },
    "User": {
      "MaxPasswordAge": 90,
      "RequireUniqueEmail": true,
      "RemindPasswordExpiryInDay": 7
    },
    "Lockout": {
      "DefaultLockoutTimeSpan": "0:15:0",
      "MaxFailedAccessAttempts": 5
    }
```
<!--security-end-->

### HtmlToPdf

This node configures the conversion of documents, such as the order invoice, to PDF. For the keys and their defaults, see [Generating PDFs](../Tutorials-and-How-tos/How-tos/generating-pdfs.md).

### LoginPageUI

This node configures the appearance and behavior of the login page.

| Node                   | Default or sample value | Description                                                                                                       |
|------------------------|-------------------------|-------------------------------------------------------------------------------------------------------------------|
| BackgroundUrl          |                         | Url for the background image of the login page. If empty, no background image is displayed.                       |
| PatternUrl             |                         | Url for the pattern image of the login page. If empty, no pattern image is displayed.                             |
| Preset                 |                         | The currently selected preset for the login page. If empty, no preset is applied.                                 |
| Presets                |                         | An array of preset configurations for the login page, allowing different visual settings for different scenarios. |
| ShowForgotPasswordLink | `true`                  | Controls whether the **Forgot password** link is displayed on the login page. Set to `false` to hide the link.    |
| Presets:Name           | "demo", "prod"...       | The name of the preset. Used for identification and selection of the preset.                                      |
| Presets:BackgroundUrl  |                         | Url for the background image specific to the preset. If empty, the default background is used.                    |
| Presets:PatternUrl     |                         | Url for the pattern image specific to the preset. If empty, the default pattern is used.                          |


**Example**

```json title="appsettings.json"
"LoginPageUI": {
    "BackgroundUrl": "",
    "PatternUrl": "",
    "Preset": "",
    "ShowForgotPasswordLink": true,
    "Presets": [
      {
        "Name": "demo",
        "BackgroundUrl": "",
        "PatternUrl": "/images/pattern-demo.svg"
      },
      {
        "Name": "prod",
        "BackgroundUrl": "",
        "PatternUrl": "/images/pattern-live.svg"
      }
    ]
  },
```


### MCP

This node configures the MCP endpoints that AI agents connect to.

<!--mcp-start-->
The settings are read from the `MCP` section:

| Node | Default or sample value | Description |
| ---- | ----------------------- | ----------- |
| PublicOrigin | "https://admin.example.com" | The public origin of the Platform. It is used in the OAuth metadata and compared with the audience of access tokens.<br>Required outside the Development environment, unless the scope has its own origin. |
| MaxRequestBodySize | 1048576 | The largest size of an MCP request, in bytes. A larger request gets `413`. If set to **0**, the size is not limited. |
| ValidateAgentTokensOnAllEndpoints | true<br>false | Checks the token of an agent in the token store on every endpoint of the Platform. When an agent is disconnected, it loses access to the REST API and GraphQL at once, not only to MCP.<br>The default is **true**. |
| AllowedOrigins | [] | Origins of web pages that may call every scope, for example, a web-based MCP client. |
| Scopes:{scope}:Enabled | true<br>false | If set to **false**, the scope has no endpoint.<br>The default is **true**. |
| Scopes:{scope}:PublicOrigin | "https://store.example.com" | The public origin of one scope. |
| Scopes:{scope}:Hosts | ["store.example.com"] | Hosts that serve the scope at **/mcp**. Add `https://{host}/mcp` to `Authorization:Resources`. |
| Scopes:{scope}:AllowedOrigins | [] | Origins of web pages that may call this scope only. |
| Scopes:{scope}:AllowSelfRegisteredClients | true<br>false | Defines whether agents that register themselves may connect to the scope.<br>If not set, the default of the scope applies: **true** for `admin`, **false** for other scopes unless their module turns it on. |

**Example**

```json title="appsettings.json"
"MCP": {
  "PublicOrigin": "https://admin.example.com",
  "Scopes": {
    "admin": {
      "AllowSelfRegisteredClients": false
    }
  }
}
```

In this example, only the agents registered by an administrator can connect to **/admin/mcp**.
<!--mcp-end-->

![Readmore](media/readmore.png){: width="25"} [MCP module](../Fundamentals/MCP/overview.md)

### MultiFactorAuthentication

This node configures the second sign-in factor the [MFA module](/platform/user-guide/latest/mfa/overview) emails to a user after their password. Like **Sanity**, it sits at the configuration root rather than under `VirtoCommerce`.

| Node | Default or sample value | Description |
| --- | --- | --- |
| TwoFactorTokenLifetime | "00:10:00" | How long the second step stays open after the password: the two-factor token of the token endpoint and the two-factor cookie of the Backoffice. |
| CodeLifetime | "00:05:00" | Available from MFA 3.1011.0. How long a code works after it is sent. The maximum is 6 minutes. Keep it longer than `CodeResendInterval`. The email shows the lifetime to the user. |
| CodeResendInterval | "00:00:30" | How often a code can be sent to a user by the same provider. Must be shorter than `TwoFactorTokenLifetime`. |
| MaxCodeAttempts | 3 | How many wrong codes a user can enter within `TwoFactorTokenLifetime`, at the token endpoint and on the Backoffice code screen together. |
| DisableEnforcement | false | Stops requiring the code whatever the settings say. A recovery switch for an administrator who can't pass the second factor. |

**Example**

```json title="appsettings.json"
{
  "MultiFactorAuthentication": {
    "TwoFactorTokenLifetime": "00:10:00",
    "CodeLifetime": "00:05:00",
    "CodeResendInterval": "00:00:30",
    "MaxCodeAttempts": 3,
    "DisableEnforcement": false
  }
}
```

!!! note
    If an administrator can no longer sign in because of MFA, set `DisableEnforcement` to `true` (or the `MultiFactorAuthentication__DisableEnforcement` environment variable) and restart the platform. Fix the account or the settings, then remove the switch. The platform logs a warning at startup while it's on.

![Readmore](media/readmore.png){: width="25"} [Enabling MFA](/platform/user-guide/latest/mfa/enabling-mfa)

### Modularity

This node configures external sources, from which modules are being installed and discovered.

<!--modularity-start-->


| Node                      | Default or sample value                         | Description                                                                                                   |
| ------------------------- | ----------------------------------------------  | ------------------------------------------------------------------------------------------------------------- |
| IncludePrerelease         | true<br>false                                   | Shows module versions marked as **Prerelease** if value is **true**.                                       |
| DiscoveryPath             | "./Modules"                                     | Relative or absolute folder location where the Platform will discover the installed modules from.             |
| ModulesManifestUrl        |                                                 | Url to the **.json file** that contains module manifests.                 |
| AuthorizationToken        |                                                 | The authorization token to access **ModulesManifestUrl**, added to the **Authorization** header, if specified.|
| AutoInstallModuleBundles  | "commerce"                                      | Group(s) of modules to install automatically during the initial Platform setup.<br>If you do not need to install anything here, provide an empty array. |

**Example**

```json title="appsettings.json"
  "ExternalModules": {
    "IncludePrerelease": false,
    "ModulesManifestUrl": "https://raw.githubusercontent.com/VirtoCommerce/vc-modules/master/modules_v3.json",
    "AuthorizationToken": "",
    "AutoInstallModuleBundles": [
      "commerce"
    ]
  }
```

<!--modularity-end-->



### Notifications

This node enables notification configuration for the Virto Commerce Notifications module.

<!--notifications-start-->

| Node                              | Default or sample value         | Description                                                               |
| --------------------------------- | ------------------------------  | ------------------------------------------------------------------------- |
| Gateway                           | "Smtp"<br>"SendGrid"            | The current notification sending gateway. The out-of-the-box implemented and supported values are **Smtp**, **SendGrid**.  |
| DefaultSender                     |                                 | This **required** setting provides sender<br>identification used by the current notification sending gateway.        |
| Smtp                              |                                 | SMTP gateway configuration.<br>Used if the **Gateway** setting has the **Smtp** value.                               |
| Smtp:SmtpServer                   |                                 | The SMTP server address for sending emails.                              |
| Smtp:Port                         |                                 | The port number to use when connecting to the SMTP server.                                                     |
| Smtp:Login                        |                                 | The login (username) for authenticating to the SMTP server.                                                     |
| Smtp:Password                     |                                 | The password for authenticating to the SMTP server.                                                            |
| Smtp:ForceSslTls                  | true<br>false                   | If **true**, forces the usage of SSL/TLS when connecting to the SMTP server.                                         |
| Smtp:CustomHeaders                |                                 | A collection of key-value pairs representing custom SMTP headers.<br>Store administrators can add, edit, and remove headers <br> to enable advanced email configuration without code changes. |
| SendGrid                          |                                 | SendGrid gateway configuration.<br>Used when the **Gateway** setting has the **SendGrid** value.                     |
| SendGrid:ApiKey                   |                                 | The API key for authenticating to the SendGrid service.                                                        |
| Notifications:DiscoveryPath       |                                 | Relative folder path in the local file system<br>that will be used to discover notification template files<br>during notification rendering. |
| Notifications:FallbackDiscoveryPath|                                | Alternative relative folder path in the local file<br>system that will be used to discover alternative template<br>files during notification rendering.<br>Templates found through this path will be used as a backup,<br>in case the templates defined in the<br>**Notifications:DiscoveryPath** setting are not found. |
| Attachments:MaxSize               | 20971520                        | Available from Notifications 3.1027.0. The maximum size of one attachment in bytes. Set to **0** to turn the limit off. |
| Attachments:AllowedLocalPaths     | []                              | Available from Notifications 3.1027.0. Folders that local files can be attached from. |
| Attachments:AllowedInternalHosts  | []                              | Available from Notifications 3.1027.0. Internal hosts that attachments can be downloaded from. |

**Example**

```json title="appsettings.json"
"Notifications": {
    "Gateway": "Smtp",
    "DefaultSender": "noreply@gmail.com",
    "Smtp": {
      "SmtpServer": "smtp.gmail.com",
      "Port": 587,
      "Login": "",
      "Password": "",
      "ForceSslTls": false,
      "CustomHeaders": {
        "X-Custom-Header": "value",
        "X-Custom-Header2": "value2"
      }
    },
    "SendGrid": {
      "ApiKey": ""
    },
    "Attachments": {
      "MaxSize": 20971520,
      "AllowedLocalPaths": [],
      "AllowedInternalHosts": []
    },
    "Notifications:DiscoveryPath": "Templates",
    "Notifications:FallbackDiscoveryPath": ""
}
```

<!--notifications-end-->


### Passkey

This node turns passkey sign-in on or off for the [Passkeys module](/platform/user-guide/latest/passkeys/overview). It sits at the configuration root rather than under `VirtoCommerce`, like **Sanity** and **MultiFactorAuthentication**.

| Node | Default or sample value | Description |
| --- | --- | --- |
| Enabled | true | Turns passkey sign-in and passkey creation on or off, in the Backoffice and on every store's Frontend. |

**Example**

```json title="appsettings.json"
{
  "Passkey": {
    "Enabled": true
  }
}
```

![Readmore](media/readmore.png){: width="25"} [Enabling Passkeys](/platform/user-guide/latest/passkeys/enabling-passkeys)

### Payments

The Payments node configures various payment gateway integrations for the Virto Commerce Platform. This section includes settings for modules such as Authorize.Net and Skyflow, enabling secure payment processing and integration with different payment service providers.

| Node            | Default or sample value               | Description                                                           |
| --------------- | ------------------------------------- | --------------------------------------------------------------------- |
| AuthorizeNet    |                                       | Configuration settings for the Authorize.Net payment gateway.         |
| Skyflow         |                                       | Configuration settings for the Skyflow payment processing module.     |
| CyberSource     |                                       | Configuration settings for the CyberSource payment processing module. |
| DataTrans       |                                       | Configuration settings for the DataTrans payment processing module. |

#### Authorize.Net

This node configures the Authorize.Net payment gateway integration, enabling secure payment processing using Accept.js and the Authorize.Net API. Confidential Authorize.Net account settings should be configured in appsettings.json.

![Readmore](media/readmore.png){: width="25"} [Configuring non-confidential settings](/platform/user-guide/latest/authorize-net/settings)


<!--authorize-net-start-->

| Node            | Default or sample value           | Description                                                      |
| --------------- | ----------------------------------| ---------------------------------------------------------------- |
| IsActive      | true<br>false                       | Toggle to enable or disable the Authorize.Net payment module.     |
| ApiLogin      | "YourApiLogin"                      | The API login ID provided by Authorize.Net.                       |
| TxnKey        | "YourTransactionKey"                | The transaction key provided by Authorize.Net.                    |


**Example**

```json title="appsettings.json"
"Payments": {
    "AuthorizeNet": {
        "IsActive": true,
        "ApiLogin": "YourApiLogin",
        "TxnKey": "YourTransactionKey",
    }
}
```

<!--authorize-net-end-->

#### Skyflow

This node configures the Skyflow payment processing module, facilitating secure handling of payment data and integration with various payment service providers.

<!--skyflow-start-->

| Node                             | Default or sample value    | Description                                                                        |
| -------------------------------- |--------------------------- | ---------------------------------------------------------------------------------- |
| tokenURI                         |                            | The URI for obtaining authentication tokens from the Skyflow API. Can be taken from credentials.json file downloaded from Skyflow dashboard. |
| vaultURI                         |                            | The URI for the Skyflow vault. Can be taken from Skyflow studio by clicking three dots on the vault and selecting **View details** action.  |
| gatewayURI                       |                            | The URI for invoking outbound connection rules. Replace **vault** with **gateway** in the **vaultURI**. |
| vaultId                          |                            | The identifier for the Skyflow vault.                                              |
| tableName                        |                            | The table name for storing credit card data.                                       |
| PaymentFormAccount               |                            | Service account configuration section with credentials taken from the Skyflow service account configuration in the previous steps. |
| PaymentFormAccount:clientID      |                            | The client ID for authentication with the Skyflow Payment Form account.            |
| PaymentFormAccount:keyID         |                            | The key ID for authentication with the Skyflow Payment Form account.               |
| PaymentFormAccount:privateKey    |                            | The private key for authentication with the Skyflow Payment Form account.          |
| IntegrationsAccount              |                            | Service account configuration section with credentials taken from the Skyflow service account configuration in the previous steps. | 
| IntegrationsAccount:clientID     |                            | The client ID for authentication with the Skyflow Integrations account.            |
| IntegrationsAccount:keyID        |                            | The key ID for authentication with the Skyflow Integrations account.               |
| IntegrationsAccount:privateKey   |                            | The private key for authentication with the Skyflow Integrations account.          |
| TargetPaymentMethod              | "AuthorizeNetPaymentMethod"| The payment method used for authorizing payments via Skyflow. To outbound Payment Service Provider API through the Skyflow connection, create an HttpClient instance IHttpServiceFactory.CreateClient("Skyflow") and execute the request to the Payment Service API with the tokenized card data.                       |
| TargetConnectionRoute            |                            | The connection route for the target payment method.                                |


!!! note
    To execute the outbound Payment Service Provider API through Skyflow connection, create an HttpClient instance IHttpServiceFactory.CreateClient("Skyflow") and execute the request to the Payment Service API with the tokenized card data. 
    
    ??? "See code example"
        ```
        public override PostProcessPaymentRequestResult PostProcessPayment(PostProcessPaymentRequest request)
            {
        ....
              if (request.Parameters["CreditCard"] != null)
              {
                  var tokenizedCard = JsonConvert.DeserializeObject<dynamic>(request.Parameters["CreditCard"]);
                  creditCard = new AuthorizeNetCreditCard
                  {
                      CardCode = tokenizedCard.Cvv,
                      CardNumber = tokenizedCard.CardNumber,
                      ExpirationDate = tokenizedCard.CardExpiration,
                      ProxyEndpointUrl = request.Parameters["ProxyEndpointUrl"],
                      ProxyHttpClientName = request.Parameters["ProxyHttpClientName"]
                  };

                  using var stream = new MemoryStream();
                  var proxyHttpClient = _httpClientFactory.CreateClient(request.CreditCard.ProxyHttpClientName);
                  var xmlSerializer = new XmlSerializer(typeof(AuthorizeNetCreateTransactionRequest));
                  using var xmlWriter = XmlWriter.Create(stream, new XmlWriterSettings
                  {
                      Encoding = new UTF8Encoding(false, true), //Exclude BOM
                      Indent = true,
                  });
                  xmlSerializer.Serialize(xmlWriter, this);
                  using var content = new StreamContent(stream);
                  content.Headers.ContentType = new MediaTypeHeaderValue(MediaTypeNames.Application.Xml);
                  var proxyRequest = new HttpRequestMessage(HttpMethod.Post, new Uri(request.CreditCard.ProxyEndpointUrl))
                  {
                      Content = content
                  };
                  var response = proxyHttpClient.Send(proxyRequest);
              }
            }
        ```

**Example**

```json title="appsettings.json"
{
  "Payments": {
    "Skyflow": {
      "tokenURI": "https://manage.skyflowapis-preview.com/v1/auth/sa/oauth/token",
      "vaultURI": "https://a370a9658141.vault.skyflowapis-preview.com",
      "gatewayURI": "https://a370a9658141.gateway.skyflowapis-preview.com",
      "vaultId": "ff9fc275bec848318361cc8928e094d1",
      "tableName": "credit_cards",
      "PaymentFormAccount": {
        "clientID": "j873500104e6439bbbeb8cec63a6d21",
        "keyID": "a70d977de5f24532810df376585031aa",
        "privateKey": "-----BEGIN PRIVATE KEY-----Base64-----END PRIVATE KEY-----"
      },
      "IntegrationsAccount": {
        "clientID": "b47bea9c61c74cf4aac3b26d09aaf825",
        "keyID": "c950c459157548f0817500288ec8ac96",
        "privateKey": "-----BEGIN PRIVATE KEY-----Base64-----END PRIVATE KEY-----"
      },
      "TargetPaymentMethod": "AuthorizeNetPaymentMethod",
      "TargetConnectionRoute": "b47bea9c61c74cf4aac3b26d09aaf825/xml/v1/request.api"

    }
  }
}
```

<!--skyflow-end-->

#### CyberSource  

This node configures the CyberSource payment gateway integration, enabling secure payment processing using CyberSource APIs.  

<!--cybersource-start-->  

| Node               | Default or sample value                | Description                                 |  
|--------------------|----------------------------------------|---------------------------------------------|  
| MerchantId         | "demo_1729579220"                      | Your CyberSource merchant ID.               |  
| MerchantKeyId      | "2eb27f6a-0000-0000-8f24-455a4d406e8a" | Your CyberSource key ID.                    |  
| MerchantSecretKey  | "8fCe4aZDNCcxjkJDGvmJS/LibE="          | Your CyberSource secret key.                |  

**Example**  

```json title="appsettings.json"
"Payments": {
    "CyberSource": {
        "MerchantId": "demo_1729579220",
        "MerchantKeyId": "2eb27f6a-0000-0000-8f24-455a4d406e8a",
        "MerchantSecretKey": "8fCe4aZDNCcxjkJDGvmJS/LibE="
    }
}
```

<!--cybersource-end-->  



#### DataTrans

This node configures the DataTrans payment gateway integration, enabling secure payment processing using the merchant credentials provided by the DataTrans service. Sensitive values such as the merchant secret should be stored in `appsettings.json` or a secure configuration source.


| Node       | Default or sample value | Description                                                        |
| ---------- | ----------------------- | ------------------------------------------------------------------ |
| MerchantId | "1110020617"            | The unique merchant identifier assigned by DataTrans.              |
| Secret     | "YourSecretKey"         | The secret key used to authenticate requests to the DataTrans API. |

**Example**
<!--datatrans-start-->

```json title="appsettings.json"
"Payments": {
  "DataTrans": {
    "MerchantId": "1110020617",
    "Secret": "eVZ5bq237EUzbpOF"
  }
}
```

<!--datatrans-end-->

### OpenTelemetry

This node controls the OpenTelemetry observability settings:

<!--opentelemetry-start-->

| Node | Default or sample value | Description |
|------|------------------------|-------------|
| OpenTelemetry.Enabled | false | Required. Enables the module. Set to `true` to activate. |
| OpenTelemetry.Endpoint | http://localhost:4317 | Required. OTLP collector endpoint (gRPC). Required to export data. |
| OpenTelemetry.ServiceName | VirtoCommerce.Platform | Optional. Service name reported in telemetry. |
| OpenTelemetry.Sources | ["VirtoCommerce.UCP"] | Optional. Activity source names to register for tracing. A module adds its own source name here to have its spans exported. |
| OpenTelemetry.Meters | ["VirtoCommerce.UCP"] | Optional. Meter names to register for metrics. A module adds its own meter name here to have its counters and histograms exported. |

```json title="appsettings.json"
{
  "OpenTelemetry": {
    "Enabled": true,
    "Endpoint": "http://localhost:4317",
    "ServiceName": "VirtoCommerce.Platform",
    "Sources": [
      "VirtoCommerce.UCP",
      "Experimental.ModelContextProtocol"
    ],
    "Meters": [
      "VirtoCommerce.UCP",
      "VirtoCommerce.Platform.Caching"
    ]
  }
}
```
<!--opentelemetry-end-->

### PlatformSettings

This node is used for Platform settings overriding.

|Node           | Default or sample value   | Description  |
| ------------- | ------------------------  | ------------ |
| Settings      |                           | Array of settings to be overridden. These settings will be read only in the admin panel.|

**Example**

```json title="appsettings.json"
"Settings":{
  "ItHasValues": true,
  "Value": 20000,
  "RestartRequired": false,
  "ModuleId": "VirtoCommerce.Sitemaps",
  "GroupName": "Sitemap|General",
  "Name": "Sitemap.RecordsLimitPerFile",
  "IsRequired": false,
  "IsHidden": false,
  "ValueType": 8,
  "DefaultValue": 10000,
  "IsDictionary": false
}
```

### ProductSnapshot

This node configures the Product Snapshot module, which captures product information at order creation so completed orders keep their original product details after catalog changes.

<!--product-snapshot-start-->

| Node    | Default or sample value | Description                                                                                              |
|---------|-------------------------|----------------------------------------------------------------------------------------------------------|
| Enabled | true<br> false          | Enables automatic product snapshot creation on new orders. Must be set to `true` to activate the module. |

**Examples**

```json title="appsettings.json"
{
  "ProductSnapshot": {
    "Enabled": true
  }
}
```

<!--product-snapshot-end-->

### PushMessages

This node configures the push notification settings for the Virto Commerce Push Messages module using Firebase Cloud Messaging (FCM).

| Node                        | Default or sample value                                           | Description                                                                 |
|-----------------------------|------------------------------------------------------------------ |-----------------------------------------------------------------------------|
| UseFirebaseCloudMessaging   | true<br> false                                                    | This **required** setting enables/disables Firebase Cloud Messaging.        |
| FcmSenderOptions            |                                                                   | Configuration settings for the FCM sender account.                          |
|    Type                     | "service_account"                                                 | The type of the FCM sender account.                                         |
|    ProjectId                |                                                                   | The project ID of the FCM project.                                          |
|    PrivateKeyId             |                                                                   | The private key ID for the FCM service account.                             |
|    PrivateKey               |                                                                   | The private key for the FCM service account.                                |
|    ClientEmail              |                                                                   | The client email for the FCM service account.                               |
|    ClientId                 |                                                                   | The client ID for the FCM service account.                                  |
|    AuthUri                  | "https://accounts.google.com/o/oauth2/auth"                       | The authentication URI for the FCM service account.                         |
|    TokenUri                 | "https://oauth2.googleapis.com/token"                             | The token URI for the FCM service account.                                  |
|    AuthProviderX509CertUrl  | "https://www.googleapis.com/oauth2/v1/certs"                      | The URL for the X509 certificate provider.                                  |
|    ClientX509CertUrl        |                                                                   | The URL for the client X509 certificate.  |
|    UniverseDomain           |                                                                   | The domain used by the FCM service account.                                 |
| FcmReceiverOptions          |                                                                   | Configuration settings for the FCM receiver account.                        |
|    ApiKey                   |                                                                   | The API key for the FCM receiver.                                           |
|    AuthDomain               |                                                                   | The authentication domain for the FCM receiver.                             |
|    ProjectId                |                                                                   | The project ID for the FCM receiver.                                        |
|    StorageBucket            |                                                                   | The storage bucket for the FCM receiver.                                    |
|    MessagingSenderId        |                                                                   | The messaging sender ID for the FCM receiver.                               |
|    AppId                    |                                                                   | The application ID for the FCM receiver.                                    |
|    VapidKey                 |                                                                   | The VAPID key for the FCM receiver.               |

**Examples**

```json title="appsettings.json"
{
  "PushMessages": {
    "UseFirebaseCloudMessaging": true,
    "FcmSenderOptions": {
      "Type": "service_account",
      "ProjectId": "vc-push-86046",
      "PrivateKeyId": "956335b2eeccd3b37ef8f6871b406a6a31e1b29a",
      "PrivateKey": "-----BEGIN PRIVATE KEY-----\n…-----END PRIVATE KEY-----\n",
      "ClientEmail": "firebase-adminsdk-5gw7s@vc-push-86046.iam.gserviceaccount.com",
      "ClientId": "117271734888260111772",
      "AuthUri": "https://accounts.google.com/o/oauth2/auth",
      "TokenUri": "https://oauth2.googleapis.com/token",
      "AuthProviderX509CertUrl": "https://www.googleapis.com/oauth2/v1/certs",
      "ClientX509CertUrl": "https://www.googleapis.com/robot/v1/metadata/x509/firebase-adminsdk-5gw7s%40vc-push-86046.iam.gserviceaccount.com",
      "UniverseDomain": "googleapis.com"
    },
    "FcmReceiverOptions": {
      "ApiKey": "AIzaSyCy9gsvKM1e77GRYw6M9rKRRSekZNAgRnI",
      "AuthDomain": "vc-push-86046.firebaseapp.com",
      "ProjectId": "vc-push-86046",
      "StorageBucket": "vc-push-86046.appspot.com",
      "MessagingSenderId": "647691501458",
      "AppId": "1:647691501458:web:2b18fc3a864469ac378b4b",
      "VapidKey": "BJyVagnZqcHI6_vwxILEfxpbVAq0F-ASE5k3WwX_F72WaQr_ysHKqhH5-8yWfUhNs9oecGcOy8kJ_m4b-OXrNFs"
    }
  }
}
```

### PushNotifications

This node configures the push notifications of the Virto Commerce Platform: how they are exchanged between Platform instances and how long their history is kept. It sits at the configuration root, not under `VirtoCommerce`.

Starting with Platform 3.1114.0, the scaling mode follows the configured services. See [Scale push notifications](../Fundamentals/Scalability/scaling-configuration-on-azure-cloud.md#scale-push-notifications). This change is not included in Stable 16.

| Node               | Default or sample value                                   | Description                                                                         |
|--------------------|-----------------------------------------------------------|-------------------------------------------------------------------------------------|
| ScalabilityMode    | "None"                                                    | Specifies the scalability mode for notifications. Possible values are `RedisBackplane`, `AzureSignalRService`, or `None`. Obsolete and ignored starting with Platform 3.1114.0. |
| HubUrl             | "https://localhost:5001/pushNotificationHub"              | The URL for connecting to the Platform's SignalR `/pushNotificationHub` as a client. This is used for syncing local notifications with other Platform instances. Obsolete and ignored starting with Platform 3.1114.0. |
| MaxNotificationsPerUser | 100 | The maximum number of notifications kept for one user. The least recently saved ones are removed first. `0` keeps all. Available starting with Platform 3.1114.0. |
| RetentionPeriod | "7.00:00:00" | How long a notification is kept after it was last saved. `00:00:00` keeps notifications without a time limit. Available starting with Platform 3.1114.0. |
| ForceWebSockets    | false                                                     | Forces the use of WebSockets for notification exchange. The host environment must support WebSockets.    |
| AzureSignalRService.ConnectionString | "Endpoint=https://{app name}.service.signalr.net;AccessKey={access key};Version=1.0;" | The connection string for Azure SignalR Service, specifying the endpoint and access key. Starting with Platform 3.1114.0, setting it turns Azure SignalR Service on. |
| RedisBackplane.ChannelName          | "VirtoCommerceChannel"                   | The name of the channel for Redis backplane, used for scaling notifications across instances. Starting with Platform 3.1114.0, it is also the prefix of the notification history keys in Redis. Environments that share one Redis must use different names. |

**Example**

```json title="appsettings.json"
{
  "PushNotifications": {
    "MaxNotificationsPerUser": 100,
    "RetentionPeriod": "7.00:00:00",
    "ForceWebSockets": false,
    "AzureSignalRService": {
      "ConnectionString": ""
    },
    "RedisBackplane": {
      "ChannelName": "VirtoCommerceChannel"
    }
  }
}
```

### Sanity

This node configures the Sanity module's webhook authorization and the named secrets its store settings reference. Unlike most nodes on this page, it sits at the configuration root rather than under `VirtoCommerce`.

| Node | Default or sample value | Description |
| ------------------------- | ------------------------- | --------------------------------------------------------------------------------------------------------- |
| WebhookSecrets | [ ] | Secrets accepted when validating a Sanity webhook signature. A request is accepted when it matches any of them, which covers several webhooks and lets a secret be rotated without downtime. Empty rejects every webhook request. |
| WebhookToleranceSeconds | 300 | How far a webhook timestamp may be from the current time, in seconds. Guards against replay. Range: 1 to 86400. |
| WebhookMaxBodySize | 10485760 | Largest webhook body accepted, in bytes. Range: 1024 to 104857600 (1 KB to 100 MB). |
| Secrets | { } | Named API tokens that the **Sanity.Projects** and **Sanity.ApiToken** store settings reference as `${name}`. Names are case-insensitive. |

**Example**

```json title="appsettings.json"
{
  "Sanity": {
    "WebhookSecrets": [ "whsec_current" ],
    "WebhookToleranceSeconds": 300,
    "WebhookMaxBodySize": 10485760,
    "Secrets": {
      "projectAToken": "sk..."
    }
  }
}
```

![Readmore](media/readmore.png){: width="25"} [Sanity module setup](../Extensibility/cms-integrations/sanity-setup.md)

### Search

This node configures full text search for the Virto Commerce Search module.

<!--search-start-->

| Node                        | Default or sample value   | Description                                                                                       |
| ----------------------------| ------------------------- | ------------------------------------------------------------------------------------------------- |
| Provider                    | "ElasticSearch"<br> "ElasticSearch8"<br> "ElasticSearch9"<br> "ElasticAppSearch"<br> "AzureSearch"<br> "AlgoliaSearch" <br> "Lucene"  | This **required** setting specifies the current search provider.  |
| Scope                       | "default"               | This setting determines the scope to use and is **required**.    |


**Examples**

Configure the search provider modules and activate them in the `Search.Provider` section, providing connection parameters as specified in the module documentation:

```json title="appsettings.json"
"Search": {
		"Provider": "ElasticAppSearch",
		"Scope": "default",
		"ElasticAppSearch": {
      "Endpoint": "https://localhost:3002",
			"PrivateApiKey": "private-key",
		  "KibanaBaseUrl": "https://localhost:5601"
		}
	}
```

Tailor the search provider per document type to optimize search performance and functionality:

```json title="appsettings.json"
{
  "Search": {
    "Provider": "ElasticAppSearch",
    "DocumentScopes": [
      {
        "DocumentType": "Category",
        "Provider": "ElasticSearch8"
      }
    ]
  }
}
```
<!--search-end-->


#### Elasticsearch

This node configures the Elasticsearch provider:

<!--elasticsearch-start-->

| Node                                       | Default or sample value                    | Description                                                                     |
| -------------------------------------------| -------------------------------------------| -------------------------------------------------------------------------------|
| Search.Provider                            | "ElasticSearch"                             | Specifies the search provider name.       |
| Search.Scope                               | "default"                                   | Specifies the common name (prefix) for all indexes. Each document type is stored in a separate index, and the full index name is **scope-{documenttype}**. This allows one search service to serve multiple indexes. The key is optional. Its default value is **default**.|
| Search.ElasticSearch.Server                |                                             | Specifies the network address and port of the Elasticsearch server.               |
| Search.ElasticSearch.User                  | "elastic"                                   | Specifies the username for either the Elastic Cloud cluster or private Elasticsearch server. |
| Search.ElasticSearch.Key                   |                                             | (Optional) Specifies the password for either the Elastic Cloud cluster or private Elasticsearch server. |
| Search.ElasticSearch.EnableCompatibilityMode | true<br>false                             | (Optional) Set this to **true** to use Elasticsearch v8.x or **false** (default) for earlier versions. |
| Search.ElasticSearch.EnableHttpCompression | true<br>false                               | (Optional) Set this to **true** to enable gzip compressed requests and responses or **false** (default) to disable compression. |
| Search.ElasticSearch.CertificateFingerprint |                                            | During development, you can provide the server certificate fingerprint. When present, it is used to validate the certificate sent by the server. The fingerprint is expected to be the hex string representing the SHA256 public key fingerprint.  |

**Examples**

=== "Elastic Cloud v8.x"

    !!! note
        Virto Commerce has its native [Elasticsearch 8.x module](https://github.com/VirtoCommerce/vc-module-elastic-search-8). The current module works with Elasticsearch 8.x in compatibility mode.

    Enable the compatibility mode for Elastic Cloud v8.x:

    ```json title="appsettings.json"
    "Search": {
        "Provider": "ElasticSearch",
        "Scope": "default",
        "ElasticSearch": {
            "EnableCompatibilityMode": "true",
            "Server": "https://4fe3ad462de203c52b358ff2cc6fe9cc.europe-west1.gcp.cloud.es.io:9243",
            "User": "elastic",
            "Key": "{SECRET_KEY}"
        }
    }
    ```

=== "Elasticsearch v8.x"

    Configure Elasticsearch v8.x without security features enabled:

    ```json title="appsettings.json"
    "Search": {
        "Provider": "ElasticSearch",
        "Scope": "default",
        "ElasticSearch": {
            "EnableCompatibilityMode": "true",
            "Server": "https://localhost:9200"
        }
    }
    ```

    Configure Elasticsearch v8.x with ApiKey authorization:

    ```json title="appsettings.json"
    "Search": {
        "Provider": "ElasticSearch",
        "Scope": "default",
        "ElasticSearch": {
            "EnableCompatibilityMode": "true",
            "Server": "https://localhost:9200",
            "User": "{USER_NAME}",
            "Key": "{SECRET_KEY}"
        }
    }
    ```

=== "Elastic Cloud v7.x"

    Configure Elastic Cloud v7.x as follows:

    ```json title="appsettings.json"
    "Search": {
        "Provider": "ElasticSearch",
        "Scope": "default",
        "ElasticSearch": {
            "Server": "https://4fe3ad462de203c52b358ff2cc6fe9cc.europe-west1.gcp.cloud.es.io:9243",
            "User": "elastic",
            "Key": "{SECRET_KEY}"
        }
    }
    ```

=== "Elasticsearch v7.x"

    Configure Elasticsearch v7.x without security features enabled:

    ```json title="appsettings.json"
    "Search": {
        "Provider": "ElasticSearch",
        "Scope": "default",
        "ElasticSearch": {
            "Server": "https://localhost:9200"
        }
    }
    ```

    Configure Elasticsearch v7.x with ApiKey authorization:

    ```json title="appsettings.json"
    "Search": {
        "Provider": "ElasticSearch",
        "Scope": "default",
        "ElasticSearch": {
            "Server": "https://localhost:9200",
            "User": "{USER_NAME}",
            "Key": "{SECRET_KEY}"
        }
    }
    ```

=== "Amazon OpenSearch Service"

    Configure Amazon OpenSearch Service:

    ```json title="appsettings.json"
    "Search": {
        "Provider": "ElasticSearch",
        "Scope": "default",
        "ElasticSearch": {
            "Server": "https://{master-user}:{master-user-password}@search-test-vc-c74km3tiav64fiimnisw3ghpd4.us-west-1.es.amazonaws.com"
        }
    }
    ```

<!--elasticsearch-end-->


#### Elastic App Search

This node configures the Elastic App Search provider:

<!--elasticappsearch-start-->


| Node                                       | Default or sample value                    | Description                                                                    |
| -------------------------------------------| -------------------------------------------| -------------------------------------------------------------------------------|
| Search.Provider                            | "ElasticAppSearch"                       | Name of the search provider.           |
| Search.Scope                               | "default"                                | (Optional) Specifies the common name (prefix) for all indexes. Each document type is stored in a separate index, and the full index name is **scope-{documenttype}**. This allows one search service to serve multiple indexes. Its default value is set to **default**.|
| Search.ElasticAppSearch.Endpoint           |                                            | Network address and port of the ElasticAppSearch server. |
| Search.ElasticAppSearch.PrivateApiKey      |                                            | API access key that can read and write against all available API endpoints. Prefixed with **private-**.|
| Search.ElasticAppSearch.KibanaBaseUrl      |                                            | Kibana base URL for accessing the Kibana Dashboard from the application menu.|
| Search.ElasticAppSearch.KibanaPath         |                                            | Path to the App Search engine in the Kibana Dashboard. Default value is **/app/enterprise_search/app_search/engines/**.

!!! note
    Endpoint and API key can be managed in the Credential menu within the App Search Dashboard panel.

**Examples**

```json title="appsettings.json"
	"Search": {
		"Provider": "ElasticAppSearch",
		"Scope": "default",
		"ElasticAppSearch": {
				"Endpoint": "https://localhost:3002",
			"PrivateApiKey": "private-key",
		  "KibanaBaseUrl": "https://localhost:5601"
		}
	}
```
##### Dynamic Boosting

The Elastic App Search provider combines static boosting from the Search Relevance Tuning panel with dynamic boosting that can be passed at runtime.

Dynamic Boosting supports both Value Boost and Functional Boosting.

Define Boost Presets as follows:

```json title="appsettings.json"
	"Search": {
		"Provider": "ElasticAppSearch",
		"Scope": "default",
		"ElasticAppSearch": {
		  "Endpoint": "https://localhost:3002",
		  "PrivateApiKey": "private-key",
		  "KibanaBaseUrl": "https://localhost:5601",

		  "BoostPresets": [
			{
			  "Name": "High",
			  "Type": "value",
			  "Operation": "add",
			  "Factor": 5,
			  "IsDefault": true
			},
			{
			  "Name": "Medium",
			  "Type": "value",
			  "Operation": "add",
			  "Factor": 3
			},
			{
			  "Name": "Low",
			  "Type": "value",
			  "Operation": "add",
			  "Factor": 3
			}
		  ]
		}
	  }
```    

Pass SearchBoost with Search Request:

```json title="appsettings.json"
searchRequest.Boosts = [new SearchBoost
	  {
				FieldName = "brand",
				Value = "Apple",
				Preset = "Medium",
		}];
```

<!--elasticappsearch-end-->


#### Elasticsearch 9

This node configures the **Elasticsearch 9** provider:

<!--elasticsearch9-start-->

| Node                                         | Default or sample value | Description                                                                |
| -------------------------------------------- | ----------------------- |--------------------------------------------------------------------------- |
| Search.Provider                              |"ElasticSearch9"      | Specifies the search provider name.<br> Must be set to `"ElasticSearch9"`.     |
| Search.Scope                                 | "default"            | Specifies the common name (prefix) for all indexes.<br>Each document type is stored in a separate index, with the full name **scope-{documenttype}**.<br>Allows one search service to handle multiple indexes. Optional. Default: "default".                                   |
| Search.ElasticSearch9.Server                 |                         | Specifies the network address and port of the Elasticsearch 9 server.        |
| Search.ElasticSearch9.User                   | "elastic"             | Specifies the username for the Elasticsearch 9 or Elastic Cloud instance.      |
| Search.ElasticSearch9.Key                    |                         | Specifies the password or API key.                                           |
| Search.ElasticSearch9.CertificateFingerprint |                         | (Optional) Used in development.<br>Validates the server certificate using the SHA256 fingerprint.        |
| Search.ElasticSearch9.EnableDebugMode        | true<br>false           | (Optional) Set to **true** to enable detailed request/response logging<br> and full stack traces on errors. Default: **false**.          |

**Examples**

=== "Elasticsearch v9.x (local server)"

    Configure a local Elasticsearch 9.x server:

    ```json title="appsettings.json"
    "Search": {
        "Provider": "ElasticSearch9",
        "Scope": "default",
        "ElasticSearch9": {
            "Server": "https://localhost:9200",
            "User": "elastic",
            "Key": "{PASSWORD}"
        }
    }
    ```

=== "Elastic Cloud v9.x"

    Configure connection to Elastic Cloud v9.x:

    ```json title="appsettings.json"
    "Search": {
        "Provider": "ElasticSearch9",
        "Scope": "default",
        "ElasticSearch9": {
            "Server": "https://vcdemo.es.eastus2.azure.elastic-cloud.com",
            "User": "elastic",
            "Key": "{SECRET_KEY}"
        }
    }
    ```

<!--elasticsearch9-end-->



#### Elasticsearch 8

This node configures the Elasticsearch 8 provider:

<!--elasticsearch8-start-->


| Node                                       | Default or sample value                    | Description                                                                      |
| -------------------------------------------| -------------------------------------------| ---------------------------------------------------------------------------------|
| Search.Provider                            | "ElasticSearch8"                         | Specifies the search provider name.       |
| Search.Scope                               | "default"                                | (Optional) Specifies the common name (prefix) for all indexes. Each document type is stored in a separate index, and the full index name is **scope-{documenttype}**. This allows one search service to serve multiple indexes. Its default value is **default**.             |
| Search.ElasticSearch8.Server                |                                           | Specifies the network address and the port of the Elasticsearch8 server.         |
| Search.ElasticSearch8.User                  | "elastic"                                 | Specifies the username for the Elasticsearch8 server.                            |
| Search.ElasticSearch8.Key                   |                                           | (Optional) Specifies the password for the Elasticsearch8 server.                 |
| Search.ElasticSearch8.CertificateFingerprint |                                          | (Optional) During development, you can provide the server certificate fingerprint. When present, it is used to validate the certificate sent by the server. The fingerprint is expected to be the hex string representing the SHA256 public key fingerprint.                         |

**Examples**

Configure local v8.x server:

```json title="appsettings.json"
"Search": {
    "Provider": "ElasticSearch8",
    "Scope": "default",
    "ElasticSearch8": {
        "Server": "https://localhost:9200",
        "User": "elastic",
        "Key": "{PASSWORD}"
    }
}
```

Configure Elastic Cloud v8.x:

```json title="appsettings.json"
"Search": {
    "Provider": "ElasticSearch8",
    "Scope": "default",
    "ElasticSearch8": {
        "Server": "https://vcdemo.es.eastus2.azure.elastic-cloud.com",
        "User": "elastic",
        "Key": "{SECRET_KEY}"
    }
}
```

<!--elasticsearch8-end-->


#### OpenSearch

This node configures the OpenSearch provider:

<!--opensearch-start-->

| Node                                        | Default or sample value | Description                                                                                                                   |
|---------------------------------------------|-------------------------|-------------------------------------------------------------------------------------------------------------------------------|
| Search.Provider                             | "OpenSearch"            | Specifies the search provider name.                                                                                           |
| Search.Scope                                | "default"               | Specifies the common name (prefix) for all indexes. Each document type is stored in a separate index, and the full index name is **scope-{documenttype}**. This allows one search service to serve multiple indexes. The key is optional. Its default value is **default**. |
| Search.OpenSearch.Server                    |                         | Specifies the network address and port of the OpenSearch server.                                                              |
| Search.OpenSearch.User                      | "openSearch"            | (Optional) Specifies the username for private OpenSearch server. Its default value is **openSearch**.                         |
| Search.OpenSearch.Password                  |                         | (Optional) Specifies the password for the private OpenSearch server.                                                          |
| Search.OpenSearch.EnableHttpCompression     | true<br>false           | (Optional) Set this to **true** to enable gzip compressed requests and responses or **false** (default) to disable compression. |

**Examples**

=== "OpenSearch v2.x without security features enabled"

    ```json title="appsettings.json"
        "Search": {
            "Provider": "OpenSearch",
            "Scope": "default",
            "OpenSearch": {
                "Server": "https://localhost:9200"
            }
        }
    ```

=== "OpenSearch v2.x with ApiKey authorization"

    ```json title="appsettings.json"
        "Search": {
            "Provider": "OpenSearch",
            "Scope": "default",
            "OpenSearch": {
                "Server": "https://localhost:9200",
                "User": "{USER_NAME}",
                "Password": "{PASSWORD}"
            }
        }
    ```

=== "Amazon OpenSearch Service"

    ```json title="appsettings.json"
        "Search": {
            "Provider": "OpenSearch",
            "Scope": "default",
            "OpenSearch": {
                "Server": "https://{master-user}:{master-user-password}@search-test-vc-c74km3tiav64fiimnisw3ghpd4.us-west-1.es.amazonaws.com"
            }
        }
    ```

<!--opensearch-end-->



#### Lucene

This node configures the Lucene search provider:

<!--lucene-start-->

| Node                                       | Default or sample value                    | Description                                                                    |
| -------------------------------------------| -------------------------------------------| -------------------------------------------------------------------------------|
| Search.Provider                            | "Lucene"                                   | Name of the search provider.                    |
| Search.Lucene.Path                         |                                            | A virtual or physical path to the root directory where indexed documents are stored.
| Search.Scope                               | "default"                                  | (Optional) Specifies the common name (prefix) for all indexes. Each document type is stored in a separate index, and the full index name is **scope-{documenttype}**. This allows one search service to serve multiple indexes. |

**Example**

```json title="appsettings.json"
"Search": {
    "Provider": "Lucene",
    "Scope": "default",
    "Lucene": {
        "Path": "/path/to/lucene/indexes"
    }
}
```

<!--lucene-end-->

#### Azure Search

This node configures the Azure Search provider:

<!--azuresearch-start-->

| Node                                       | Default or sample value                    | Description                                                                    |
| -------------------------------------------| -------------------------------------------| -------------------------------------------------------------------------------|
| Search.Provider                            | "AzureSearch"                              | Name of the search provider.               |
| Search.AzureSearch.SearchServiceName       |                                            | The name of the search service instance in your Azure account. Example: SERVICENAME.search.windows.net.|
| Search.AzureSearch.AccessKey               |                                            | The primary or secondary admin key for this search service.                    |
| Search.AzureSearch.QueryParserType         | Simple<br>Full                         | Type of Query Languages. **Simple** (default) or **Full**.                         |                
| Search.Scope                               | "default"                                  | (Optional) Specifies the common name (prefix) for all indexes. Each document type is stored in a separate index, and the full index name is **scope-{documenttype}**. This allows one search service to serve multiple indexes. |


**Example**

```json title="appsettings.json"
"Search": {
    "Provider": "AzureSearch",
    "Scope": "default",
    "AzureSearch": {
        "SearchServiceName": "YOUR_SEARCH_SERVICE_NAME.search.windows.net",
        "AccessKey": "YOUR_SEARCH_SERVICE_ACCESS_KEY",
        "QueryParserType": "Simple"
    }
}
```

<!--azuresearch-end-->


#### Algolia

This node configures the Algolia search provider:

<!--algolia-start-->

| Node                                       | Default or sample value                    | Description                                                                    |
| -------------------------------------------| -------------------------------------------| -------------------------------------------------------------------------------|
| Search.Provider                            | "AlgoliaSearch"                            | Name of the search provider.             |
| Search.AlgoliaSearch.ApiId                 |                                            | The API id for Algolia server.                                                 |
| Search.AlgoliaSearch.ApiKey                |                                            | The API key for either Algolia server.                                         |


**Example**

```json title="appsettings.json"
"AlgoliaSearch": {
    "AppId": "API_ID",
    "ApiKey": "API_KEY"
}
```

<!--algolia-end-->


#### SecurityHeaders

This node configures security-related HTTP headers in the Virto Commerce Platform.

| Node           | Default or sample value | Description                                                                                                       |
|----------------|-------------------------|-------------------------------------------------------------------------------------------------------------------|
| FrameOptions   | "Deny"                  | Specifies the `X-Frame-Options` header configuration. Allowed values are `Deny` (default), `SameOrigin`, or a custom URI.|
| FrameAncestors | "Self"                  | Configures the `frame-ancestors` directive within the `Content-Security-Policy` header. Allowed values are `None`, `Self`, or a custom URI. The **appsettings.json** file of the Platform sets `Self`. If the key is missing, `None` is used. |

`FrameOptions` and `FrameAncestors` are the only configurable security headers. Other `Content-Security-Policy` directives, for example, `script-src`, `default-src`, or `connect-src`, are not exposed here; set them at the reverse proxy or CDN if you need them.

**Example**

```json title="appsettings.json"
{
  "SecurityHeaders": {
    "FrameOptions": "Deny",
    "FrameAncestors": "Self"
  }
}
```

### SecurityPosture

This node configures the [Security Posture module](/platform/user-guide/latest/security-posture/overview) 3.1100.0 and higher.

| Node | Default or sample value | Description |
| --- | --- | --- |
| SelfUrl | "https://admin.example.com" | The address the module uses to reach its own Platform, for example behind a proxy. If empty, the module uses the first address the server listens on. |
| Guard:Operators | [] | User names of the permanent operators of Security Guard. Restart the Platform after you change the list. |
| Notifications:BackofficeUrl | "https://admin.example.com" | The back office address for links in security emails. Takes precedence over the module setting. Empty by default. |
| Feeds:PrivateSasToken | | The SAS URL of the private security advisories feed, as provided by Virto Commerce. Keep it in a secret store. |

### SEO

This node configures SEO entry resolution for the Virto Commerce SEO module.

<!--seo-start-->

| Node                                     | Default or sample value  | Description                                                                                                         |
| ---------------------------------------- | -------------- | ------------------------------------------------------------------------------------------------------------------- |
| SeoInfoResolver:ObjectTypePriority | "Pages", "ContentFile", "Catalog", "Category", "CatalogProduct" | This setting defines the **priority order** for resolving SEO entries when multiple types match the same permalink. |

**Example**

Configure the priority order for resolving SEO entries using the `Seo.SeoInfoResolver.ObjectTypePriority` key. The system will use this order to determine which entity to associate with a given permalink when multiple matches exist.

```json title="appsettings.json"
"Seo": {
  "SeoInfoResolver": {
    "ObjectTypePriority": [
      "Pages",
      "ContentFile",
      "Catalog",
      "Category",
      "CatalogProduct"
    ]
  }
}
```

In the above example, if both a `Page` and a `Category` are associated with the same permalink, the system will resolve it to the `Page` because it has higher priority in the list.

<!--seo-end-->


### Serilog

This node configures the Serilog logging library, allowing customization of logging providers, minimum severity levels, and other logging-related settings.

| Node          | Default or sample value                                             | Description                                                                      |
| ------------- | ------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| Using         | "Serilog.Sinks.Console"<br>"Serilog.Sinks.Debug"                    | List of assemblies for logging providers in which<br>configuration methods reside.  |
| MinimumLevel  | Information<br> Warning <br> Error <br> Debug <br> Trace            | Minimum severity level of log messages.                                          |
| WriteTo       | "Console" <br> "Debug"                                              | Specifies the sinks to which log events will be written.                           |
| Enrich        | "FromLogContext"                                                    | List of enrichers that will add additional properties to log events.               |

**Example**

```json title="appsettings.json"
"Serilog": {
    "Using": [
      "Serilog.Sinks.Console",
      "Serilog.Sinks.Debug"
    ],
    "MinimumLevel": {
      "Default": "Information"
    },
    "WriteTo": [
      "Console",
      "Debug"
    ],
    "Enrich": [
      "FromLogContext"
    ]
}
```


### SignInMethodDefaults

This node sets which [sign-in methods](/platform/user-guide/latest/security/sign-in-methods) are on by default for each account type. It is available from Platform 3.1123.0.

| Node | Default or sample value | Description |
| --- | --- | --- |
| {account type}:{method} | true<br>false | Turns the method on or off for accounts of this type. |
| *:{method} | true<br>false | Applies to every account type that has no value of its own for the method. |

A method without a value is on. Account types and method names are not case-sensitive. An account without a type is treated as **Customer**.

**Example**

```json title="appsettings.json"
"SignInMethodDefaults": {
  "Manager": {
    "Password": false
  },
  "*": {
    "Password": true
  }
}
```

In this example, managers cannot sign in with a password, unless an administrator turns it on for their account.

Keep in mind the following:

* A value set for an account takes precedence over the default.
* Administrators are not affected by the defaults.
* A changed default does not remove passwords and does not end open sessions.
* If **Password** is off by default for an account type, accounts of this type cannot be created with a password. For the **Customer** type, this also blocks registration with a password on the Frontend.
* Before you turn a method off, make sure the accounts have another one they can use. For example, OTP works only for customers on the Frontend, so it does not replace the password for managers.
* The Platform does not start if every method of an account type is off. A method name that is not installed is reported as a warning in the log.
* If you renamed the password method in `PasswordLogin:AuthenticationType`, use the new name.

### Tax

This setting is used to configure tax providers.

<!--tax-start-->


| Node                    | Default or sample value   | Description                                                                                           |
|-------------------------|---------------------------|-------------------------------------------------------------------------------------------------------|
| FixedRateTaxProvider  | true<br>false         | Determines whether the **FixedRateTaxProvider** is enabled or disabled. When set to **false**, the **FixedRateTaxProvider** is not active, and tax calculations will not be performed using this provider. When set to **true**, the **FixedRateTaxProvider** will be enabled, allowing the Platform to use fixed-rate tax calculations. |
| Avalara.AccountNumber  | required           | The account number provided by Avalara during registration. This is required for authentication. |
| Avalara.LicenseKey     | required           | The license key provided by Avalara. This key is used for secure communication with Avalara’s tax calculation service. |


**Example**

=== "Fixed rate tax provider"
    ```json title="appsettings.json"
    "Tax": {
        "FixedRateTaxProvider": {"Enabled": false}
    }
    ```

=== "Avalara tax provider"
    ```json title="appsettings.json"
    "Tax": {
        "Avalara": {
            "AccountNumber": "********",
            "LicenseKey": "**************"
        }
    }
    ```

<!--tax-end-->



### Weaviate

The Intent Search module uses Weaviate as its vector database for semantic search, intent classification, and product categorization. This configuration section defines how the module connects to Weaviate and manages authentication, performance, retries, and fault-tolerance when communicating with the Weaviate cluster.

| Node                               | Default or sample value | Description                                                    |
| ---------------------------------- | ------------- | -------------------------------------------------------------- |
| Url                                | –             | The endpoint of your Weaviate cluster.                         |
| ApiKey                             | –             | Authentication key for Weaviate.                               |
| HuggingFaceToken                   | –             | Token used to authenticate against Hugging Face APIs.          |
| TimeoutSeconds                     | 30            | Maximum allowed time for Weaviate requests.                    |
| MaxRetries                         | 3             | Number of retry attempts for transient failures.               |
| MaxConnectionsPerServer            | 10            | Connection limit for outbound requests to improve concurrency. |
| EnableCircuitBreaker               | true <br> false | Enables resilience to repeated failures.                       |
| CircuitBreakerFailureThreshold     | 5             | Number of failed requests before the circuit opens.            |
| CircuitBreakerBreakDurationSeconds | 30            | Duration the circuit remains open before retrying.             |



<!--weaviate-start-->

```json title="appsettings.json"
{
  "Weaviate": {
    "Url": "http://localhost:8080",
    "ApiKey": "your-weaviate-api-key",
    "HuggingFaceToken": "your-huggingface-token",
    "TimeoutSeconds": 30,
    "MaxRetries": 3,
    "MaxConnectionsPerServer": 10,
    "EnableCircuitBreaker": true,
    "CircuitBreakerFailureThreshold": 5,
    "CircuitBreakerBreakDurationSeconds": 30
  }
}
```

<!--weaviate-end-->





### UCP

This node configures the UCP protocol adapter.

<!--ucp-start-->
This configuration node configures the UCP protocol adapter. Starting with UCP 3.1011.0, the store, its URL, and its settings replace most of the keys. Except for `PublicOrigin`, the obsolete keys work as a fallback, and the Platform logs a warning at startup for each one.

| Node | Default or sample value | Description |
| ------------------------- | ------------------------- | --------------------------------------------------------------------------------------------------------- |
| DefaultStoreId | "store-acme" | Obsolete starting with UCP 3.1011.0. The store is found by the host of the request. For other hosts, use `VirtoCommerce:Stores:DefaultStore`. |
| DefaultCurrency | "USD" | Obsolete starting with UCP 3.1011.0. The default currency of the store is used. |
| DefaultCultureName | "en-US" | Obsolete starting with UCP 3.1011.0. The default language of the store is used. |
| UcpBaseUrl | "https://store.example.com/ucp/v1" | Obsolete starting with UCP 3.1011.0. The URL of the store is used. |
| StorefrontOrigin | "https://store.example.com" | Obsolete starting with UCP 3.1011.0. The URL of the store is used. |
| PublicOrigin | "https://store.example.com" | Obsolete starting with UCP 3.1011.0. Use the URL of the store or `MCP:Scopes:ucp:PublicOrigin`. Until you remove the key, it overrides the URL of every store in the discovery profile and in the token audience. |
| HandoffUrlTemplate | "https://store.example.com/checkout?ucp_session={token}" | Obsolete starting with UCP 3.1011.0. Use the `UCP.CheckoutUrlTemplate` store setting. |
| HandoffTokenTtlMinutes | 15 | Obsolete starting with UCP 3.1011.0. Use the `UCP.CheckoutLinkLifetimeMinutes` store setting. |
| AnonymousCatalog | true | If set to **false**, the MCP endpoint asks buyers to sign in from the first request, even if the store allows anonymous users. It does not restrict the REST API.<br>The default is **true**. |
| Observability.InputCaptureMode | "ErrorsOnly" | Defines when selected input values of an operation are written to logs and traces: `ErrorsOnly` (default), `Always`, or `None`. |
| Observability.EnableApplicationInsightsCompatibilityBridge | false | Removed in UCP 3.1011.0. |

**Example**

```json title="appsettings.json"
"UCP": {
  "AnonymousCatalog": true,
  "Observability": {
    "InputCaptureMode": "ErrorsOnly"
  }
}
```
<!--ucp-end-->

![Readmore](media/readmore.png){: width="25"} [UCP module](../Fundamentals/UCP/overview.md)

### StoreAssets

This node restricts which source hosts are rewritten onto a store's custom asset URL.

<!--storeassets-start-->
When a store has a custom **Store asset URL**, the Platform rebases absolute asset URLs onto it at query time. The `VirtoCommerce:StoreAssets` node limits that rewrite to specific source hosts.

| Node | Default or sample value | Description |
| --- | --- | --- |
| KnownAssetHosts | [] | Source hosts whose absolute asset URLs may be rebased onto the store asset URL. When empty, the rewrite is not restricted by host. |

**Example**

```json title="appsettings.json"
"VirtoCommerce": {
  "StoreAssets": {
    "KnownAssetHosts": [
      "cdn.example.com",
      "https://mycompany.blob.core.windows.net"
    ]
  }
}
```
<!--storeassets-end-->

![Readmore](media/readmore.png){: width="25"} [Store query](../GraphQL-Storefront-API-Reference-xAPI/Store/queries/store.md)

### Webhooks

This node configures the [Webhooks module](/platform/user-guide/latest/webhooks/overview) 3.1009.0 and higher.

| Node | Default or sample value | Description |
| --- | --- | --- |
| AllowedInternalHosts | ["erp.example.local"] | Host names or IP addresses of internal receivers. Other receivers must have a public address. Empty by default. |
| ExcludedPayloadProperties | [] | Names of the properties that are never sent, at any level of the payload. Added to the built-in list. |
| ExcludedPayloadPaths | {} | JSON paths that are never sent, grouped by the full name of the entity type. Use `*` for all types. Added to the built-in list. |

## Hierarchic keys and separators

When working with keys, one should follow these rules:

* Within the Configuration API, a colon separator (`:`) works on all platforms.
* In environment variables, a colon separator may not work on all platforms. A double underscore, `__`, is supported by all platforms and is automatically converted into a colon `:`.
* In Azure Key Vault, hierarchic keys use double hyphen `--` as a separator. The Azure Key Vault configuration provider automatically replaces `--` with a `:` when the secrets are loaded into the app configuration.

??? Example "Configuring ElasticSearch on localhost in the `appsettings.json` file"
    ![Configuration with the appsettings.json file](media/01-configuring-with-appsettings.png)


??? Example "Configuring `VirtoCommerce ConnectionString` and other settings through **environment variables** in the **docker-compose.yml** file"
    ![Configuring the environment variables with Docker)](media/02-configuring-docker.png)

??? Example "Configuring `AzureSearch` and other settings trough the **Application settings** in **Azure**"
    ![Application settings in Azure](media/03-app-settings-azure.png)

![Readmore](media/readmore.png){: width="25"} [ASP.NET configuration guide](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/configuration/?view=aspnetcore-3.1#configuration-keys-and-values)


<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../../Fundamentals/Caching/01-overview">← Fundamentals </a>
    <a href="../../Platform-Manager/style-guide">Platform Manager  →</a>
</div>
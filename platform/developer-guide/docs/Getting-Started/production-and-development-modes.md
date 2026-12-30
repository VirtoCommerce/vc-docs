# Production and Development Modes

Starting with Platform 3.1108.0, the Platform starts with different defaults depending on the mode it runs in. In Production mode, it uses secure defaults: stronger passwords, a short Backoffice idle timeout, MFA, and no API explorers. In Development mode, it uses quieter logs and longer sessions that are convenient on a local machine.

This page explains how the mode is chosen, which defaults differ, how to override them, and what to check before going live.

## How the mode is chosen

The mode comes from the `ASPNETCORE_ENVIRONMENT` environment variable:

| Value | Mode | Configuration file layered on top of **appsettings.json** |
| --- | --- | --- |
| `Production` or not set | Production | **appsettings.Production.json** |
| `Development` | Development | **appsettings.Development.json** |
| Any other value, for example `Staging` | That environment | **appsettings.{value}.json**, if it exists. The Platform ships no such file, so the **appsettings.json** values apply. |

When the variable is not set, .NET runs the application in Production mode. The Platform Docker image does not set it, so a container runs in Production mode unless you set the variable.

!!! note
    [start-local](Installation-Guide/start-local.md) runs the Platform container with `ASPNETCORE_ENVIRONMENT=Development`, so a local installation does not get the Production defaults.

To run the Platform in Development mode, set the variable before starting it:

```bash
ASPNETCORE_ENVIRONMENT=Development dotnet VirtoCommerce.Platform.Web.dll
```

In Visual Studio, the **VirtoCommerce.Platform.Web** launch profile already sets `ASPNETCORE_ENVIRONMENT=Development`.

## Production defaults

The following values differ from **appsettings.json** when the Platform runs in Production mode:

| Setting | appsettings.json | Production | Effect |
| --- | --- | --- | --- |
| `IdentityOptions:Password:RequiredLength` | 8 | 12 | New and changed passwords must have at least 12 characters. Existing passwords keep working. |
| `IdentityOptions:Password:RequireDigit` | `false` | `true` | New passwords must contain a digit. |
| `IdentityOptions:Password:PasswordHistory` | Not set (off) | 4 | A user cannot reuse any of their last 4 passwords. |
| `IdentityOptions:User:MaxPasswordAge` | 90 | 180 | Passwords expire after 180 days. |
| `IdentityOptions:Lockout:DefaultLockoutTimeSpan` | `0:15:0` | `0:30:0` | An account locks for 30 minutes after 5 failed sign-in attempts. |
| `Authorization:CookieExpireTimeSpan` | `01:00:00` | `00:15:00` | The Backoffice signs out after 15 minutes without activity. |
| `VirtoCommerce:Swagger:Enable` | `true` | `false` | Swagger UI and the API description at **/docs** are not served. |
| `VirtoCommerce:GraphQLPlayground:Enable` | `true` | `false` | GraphQL Playground is not served. |
| `VirtoCommerce:FileExtensionsBlackList` | Empty | 22 extensions | Assets refuses uploads of `.exe`, `.dll`, `.com`, `.scr`, `.msi`, `.bat`, `.cmd`, `.ps1`, `.psm1`, `.vbs`, `.hta`, `.jar`, `.sh`, `.asp`, `.aspx`, `.ashx`, `.asmx`, `.axd`, `.cshtml`, `.vbhtml`, `.php` and `.jsp` files. |
| `Crud:MaxResultWindow` | 2147483647 | 10000 | An API search request cannot page past 10,000 records. |
| Setting `VirtoCommerce.Platform.Security.SignInLogRetentionDays` | 30 | 365 | The [sign-in log](/platform/user-guide/latest/security/sign-in-log) keeps a year of entries. |
| Setting `MultiFactorAuthentication.Enabled` | `false` | `true` | With the MFA module installed, every Backoffice sign-in asks for a code sent by email. See [MFA](/platform/user-guide/latest/mfa/overview). |

The Production file also sets `VirtoCommerce:AllowInsecureHttp` and `MultiFactorAuthentication:DisableEnforcement` to `false` explicitly, and keeps the minimal log levels it had before.

The last two rows are Platform settings, not configuration keys. The Production file changes only their default value through `VirtoCommerce:Settings:Override:DefaultValue:Global`. A value that an administrator saved in **Settings** still wins. A setting of a module that is not installed is ignored.

!!! note
    The Platform no longer locks inactive accounts and does not read the `IdentityOptions:Lockout:AutoAccountsLockoutJobEnabled` and `IdentityOptions:Lockout:LockoutMaximumDaysFromLastLogin` keys. To lock or warn accounts after a period without sign-in, install the [Account Lockout](https://github.com/VirtoCommerce/vc-module-account-lockout) module: it has a policy per user type and per store, warning emails and a journal. The module takes `IdentityOptions:Lockout:CronAutoAccountsLockoutJob` as the default schedule of its job unless `IdentityOptions:Lockout:AutoAccountsLockoutJobEnabled` is `false`.

!!! warning
    The Account Lockout module counts the last interactive sign-in, which the sign-in form, the password grant and external sign-in record. Refresh tokens, API keys, Basic authentication and the client credentials flow do not update it. A customer who stays signed in through refresh tokens, or a service account that signed in interactively once and then works only with an API key, gets locked by the module. Unlike the removed Platform job, the module also locks accounts that never signed in interactively, counting from the creation of the account.

## Development defaults

The following values differ from **appsettings.json** when the Platform runs in Development mode:

| Setting | appsettings.json | Development | Effect |
| --- | --- | --- | --- |
| `Serilog:MinimumLevel:Override` | Not set | `Warning` for `Microsoft.AspNetCore`, `Microsoft.EntityFrameworkCore.Database.Command` and `System.Net.Http.HttpClient` | The log levels of the ASP.NET Core template. Executed SQL commands and HTTP calls are not logged. Warnings and errors are still shown. |
| `IdentityOptions:User:MaxPasswordAge` | 90 | 0 | Passwords do not expire. |
| `Authorization:CookieExpireTimeSpan` | `01:00:00` | `12:00:00` | The Backoffice stays signed in for 12 hours without activity. |
| `Authorization:ClientRegistration:ClientIdMetadataDocuments:AllowLoopbackInDevelopment` | `false` | `true` | OAuth clients can use client ID metadata documents hosted on localhost. |
| `SecurityHeaders:FrameOptions` | `Deny` | `SameOrigin` | [Admin Shell](/platform/user-guide/latest/admin-shell/overview) can show the AngularJS Backoffice in a same-origin frame. |
| `Assets:FileSystem:PublicUrl`, `Content:FileSystem:PublicUrl` | Not set | `http://localhost:10645/...` | File URLs match the URL of the Visual Studio launch profile. |

To see SQL commands in Development mode, set `Serilog__MinimumLevel__Override__Microsoft.EntityFrameworkCore.Database.Command` to `Information`.

## Override a default

Environment variables override every value from the configuration files. Use a double underscore (`__`) as the separator. For example, to turn Swagger back on in a staging environment that runs in Production mode:

```bash
VirtoCommerce__Swagger__Enable=true
```

You can also change a value in your own **appsettings.Production.json**. Common overrides:

| Goal | Environment variable |
| --- | --- |
| Keep the previous password length. | `IdentityOptions__Password__RequiredLength=8` |
| Turn off password history. | `IdentityOptions__Password__PasswordHistory=0` |
| Lengthen the Backoffice idle timeout to 1 hour. | `Authorization__CookieExpireTimeSpan=01:00:00` |
| Turn off MFA by default. | `VirtoCommerce__Settings__Override__DefaultValue__Global__MultiFactorAuthentication.Enabled=false` |
| Sign in when an administrator is locked out by MFA. | `MultiFactorAuthentication__DisableEnforcement=true` |

![Readmore](media/readmore.png){: width="25"} [appsettings.json reference](../Configuration-Reference/appsettingsjson.md)

![Readmore](media/readmore.png){: width="25"} [Passwords management](../Fundamentals/Security/passwords-management.md)

## Before going live

Check the following before you upgrade a production installation to Platform 3.1108.0 or higher, or launch a new one:

1. Make sure `ASPNETCORE_ENVIRONMENT` is not set to `Development` on production hosts.
1. Configure email sending and give every administrator a real email address, so they can receive MFA codes. Keep `MultiFactorAuthentication__DisableEnforcement` ready as a recovery switch.
1. Tell Backoffice users that passwords need 12 characters and a digit at the next change, and that the Backoffice signs out after 15 idle minutes.
1. Find service accounts and customers that sign in only through API keys or refresh tokens. Make sure they sign in interactively at least every 90 days, or turn off the inactivity lockout job.
1. Point integrators who read the API description from **/docs** to a non-production environment.
1. Check that no store or module uploads files with the blocked extensions.
1. Review your own **appsettings.Production.json** and environment variables: they override the new defaults.

<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../installation-deployment-options">← Installation and deployment options</a>
    <a href="../choosing-admin-ui">Choosing the admin UI →</a>
</div>

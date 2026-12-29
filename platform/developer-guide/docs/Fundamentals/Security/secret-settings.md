# Secret Settings

Settings of the `SecureString` type hold credentials, such as API keys and client secrets of payment providers. Starting with Platform 3.1119.0, the REST API does not return their values. Modules still read the real values in code.

## Read secret settings through REST API

A response with a secret setting contains a mask instead of the value:

| Field | Content |
| --- | --- |
| `value`, `defaultValue` | `********`. An empty value stays empty, so a client can see that the value is not set. |
| `valueFingerprint` | Eight hexadecimal characters calculated from the value. |

The fingerprint shows whether a value has changed or whether two values differ. It is calculated with a key, which you can [configure](../../Configuration-Reference/appsettingsjson.md#securesettings).

`GET api/platform/settings/values/{name}` returns the mask of a secret setting only to users with the `platform:setting:read` permission. Other users get `403`.

Export and import keep the real values, so store backups in a safe place.

!!! warning
    An integration that reads a credential from the settings API gets the mask after the upgrade. Pass the credential to the integration another way, for example through a key vault or an environment variable.

## Save secret settings

The Backoffice shows the mask in a password field. The result of saving depends on the value you send:

| Sent value | Result |
| --- | --- |
| `********` | The stored value is kept. |
| Another value | The stored value is replaced. |
| Empty | The stored value is cleared. |

A client can therefore read an entity with its settings, change other fields and save it back without losing the credentials.

## Declare secret settings in module

To protect the credentials your module keeps in settings, declare them with the `SecureString` type:

```csharp title="ModuleConstants.cs"
public static SettingDescriptor ApiSecret { get; } = new()
{
    Name = "MyModule.ApiSecret",
    GroupName = "My module|General",
    ValueType = SettingValueType.SecureString,
};
```

A credential declared as `ShortText` is returned as is. Do not read a secret setting in browser code, because the browser gets only the mask.

If a credential is the same for all stores, keep it in the configuration instead of settings.

<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../passwords-management">← Passwords management</a>
    <a href="../configuration">Configuration →</a>
</div>

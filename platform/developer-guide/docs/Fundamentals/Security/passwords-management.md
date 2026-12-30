# Passwords Management

Virto Commerce uses **ASP.NET Core Identity** for user authentication and password management. All key password-related settings can be configured in the `IdentityOptions` section of your **appsettings.json** file. This allows you to define password strength, expiration rules, lockout behavior, and other security requirements.

This guide explains what each configuration option means and how to adjust it for your security needs.

## Adjust password strength requirements

The `Password` node controls what a user’s password must contain.

| Setting                                     | Meaning                                                                       |
| ------------------------------------------- | ----------------------------------------------------------------------------- |
| **Password:RequiredLength**                 | Sets the minimum number of characters a password must contain.                |
| **Password:RequireDigit**                   | When set to `true`, the password must include at least one number (0–9).      |
| **Password:RequireNonAlphanumeric**         | When `true`, requires characters like `!@#%` etc.                             |
| **Password:RepeatedResetPasswordTimeLimit** | Controls how soon a user can reset their password again after a recent reset. |


If you want stricter rules, set more requirements to `true` and increase `RequiredLength`.
If you need a simpler flow (for testing or internal systems), you can relax these rules.


**Example: Strong password policy**

```json title="appsettings.json"
"Password": {
  "RequiredLength": 12,
  "RequireDigit": true,
  "RequireNonAlphanumeric": true,
  "RepeatedResetPasswordTimeLimit": "0:05:0"
}
```


## Set password expiration and user account policies

Password expiration rules are controlled under the `User` node.

| Setting                            | Meaning                                                                                                                    |
| ---------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| **User:MaxPasswordAge**            | Number of days a password remains valid. After this period, the user must set a new one. Set to `0` to disable expiration. |
| **User:RequireUniqueEmail**        | Ensures each email is used by only one account.                                                                            |
| **User:RemindPasswordExpiryInDay** | How many days before expiration the system starts warning the user.                                                        |

If you want passwords to expire every 90 days, keep the default.
If you prefer no expiration, set `MaxPasswordAge` to `0`.


**Example: Forced password expiration**

```json title="appsettings.json"
"User": {
  "MaxPasswordAge": 90,
  "RequireUniqueEmail": true,
  "RemindPasswordExpiryInDay": 7
}
```


## Set address for password reset links

Starting with Platform 3.1116.0, you can set the public address used in the links of password reset emails:

```json title="appsettings.json"
"IdentityOptions": {
  "Password": {
    "ResetPasswordBaseUrl": "https://admin.example.com"
  }
}
```

Use an absolute `http` or `https` address. It can contain a path, for example `https://example.com/platform`, but not a query or a fragment. The Platform does not start if the address is not valid.

If the value is empty, the Platform detects the address and writes a warning to the log. We recommend setting the address in every environment. If you cannot set it, configure [AllowedHosts](../../Configuration-Reference/appsettingsjson.md#allowedhosts).

If the Platform runs behind a reverse proxy, also list the proxy in [ForwardedHeaders](../../Configuration-Reference/appsettingsjson.md#forwardedheaders).

## Enable or disable the unique email requirement

By default, Virto Commerce requires every user account to use a unique email address. The check is controlled by `IdentityOptions:User:RequireUniqueEmail` in **appsettings.json**.

| Value | Behavior |
| --- | --- |
| `true` (default) | Each email address can be linked to only one user account. Registration attempts that reuse an existing email are rejected. |
| `false` | Multiple accounts may share the same email address. Email-based sign-in and password recovery become ambiguous in this mode. Use this option only when the username is the canonical sign-in identifier. |

To disable the check, set the value to `false` and restart the Platform:

```json title="appsettings.json"
"User": {
  "RequireUniqueEmail": false
}
```

For Frontend flows that need to pre-check whether an email is already taken before submitting a registration, use the [checkEmailUniqueness](../../GraphQL-Storefront-API-Reference-xAPI/Profile/Queries/checkEmailUniqueness.md) GraphQL query.


## Managing lockout rules after failed login attempts

The `Lockout` node helps protect accounts from brute-force attacks.

| Setting                            | Meaning                                                                                 |
| ---------------------------------- | --------------------------------------------------------------------------------------- |
| **Lockout:DefaultLockoutTimeSpan** | The time a user must wait before trying to log in again after too many failed attempts. The default is 15 minutes. |
| **Lockout:MaxFailedAccessAttempts** | The number of failed attempts after which the account is locked. The default is 5. |


If you want more protection, increase the lockout duration.
If users complain about being locked too often, reduce it.

**Example: Stricter lockout**

```json title="appsettings.json"
"Lockout": {
  "DefaultLockoutTimeSpan": "0:30:0",
  "MaxFailedAccessAttempts": 5
}
```

Starting with Platform 3.1122.0, a successful password change resets the number of failed attempts.

### Lockout and open sessions

In Platform 3.1120.0 and higher, the effect of a lockout on open sessions depends on its cause:

| Cause | Open sessions |
| --- | --- |
| An administrator locks the account. | All sessions of the user end. |
| The [Account Lockout](https://github.com/VirtoCommerce/vc-module-account-lockout) module locks an inactive account. | All sessions of the user end. |
| The user enters a wrong password too many times. | Open sessions continue. New sign-ins are refused until the lockout ends. |

If your custom code locks users, see [Lock users from code](extensions/extending-usermanager-and-rolemanager.md#lock-users-from-code).

### Lockout with Basic authentication

Starting with Platform 3.1104.0, lockout also applies to Basic authentication (the `Authorization: Basic` header, accepted on every API endpoint). Basic authentication works the same way as the `/connect/token` and `/api/platform/security/login` endpoints:

* Each wrong password counts toward `Lockout:MaxFailedAccessAttempts`. A locked user is refused.
* An unknown user, a wrong password and a locked account all return the same "Invalid user name or password." message.
* A failed attempt takes at least 150 ms, so the response time does not reveal whether the user name exists. Successful requests are not delayed.
* Each failed attempt is written to the [sign-in log](/platform/user-guide/latest/security/sign-in-log) with the sign-in type `Password` and the provider `BasicAuthentication`, when the sign-in log is enabled. Successful attempts are not recorded, because Basic authentication sends the password with every request.
* When `PasswordLogin:Enabled` is `false`, only administrators can authenticate with Basic authentication.

!!! warning
    An integration that keeps sending an outdated password over Basic authentication locks its own service account for `Lockout:DefaultLockoutTimeSpan`. Move such integrations to [API keys](authentication/api-key-authentication.md).



<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../security-in-depth">← Security-in-depth </a>
    <a href="../secret-settings">Secret settings →</a>
</div>
# Security Changes in December 2026

In December 2026, several Platform, module and xAPI releases changed security-related behavior. Check roles, integrations, custom modules and custom frontends before you upgrade.

This page lists the changes in the Edge releases and links to the pages that describe them.

## Platform

The following changes are in the Platform releases:

| Change | Version | What to check | Details |
| ------ | ------- | ------------- | ------- |
| Setting passwords, changing user names and emails, and creating or replacing API keys of other users require the `platform:security:update:credentials` permission. | 3.1123.0 | Roles are not changed during the upgrade. Add the permission to the roles that need it and select the account types. | [Managing sign-in methods](/platform/user-guide/latest/security/sign-in-methods#permissions) |
| Sign-in methods can be turned on and off for each account. The password method is turned off for employee accounts that have no password and have already signed in. | 3.1123.0 | If such an employee needs a password, turn the method on and send a set-password link. | [Managing sign-in methods](/platform/user-guide/latest/security/sign-in-methods) |
| The REST API returns `********` instead of the values of secret settings. | 3.1119.0 | Integrations that read credentials from the settings API. Custom modules have to declare credentials as `SecureString`. | [Secret settings](../Fundamentals/Security/secret-settings.md) |
| Files from **/cms-content** and **/assets** are served with headers that do not let documents run scripts. | 3.1119.0 | Uploaded HTML pages that rely on scripts. Add the folders with a custom public URL to the list. | [StaticFilesSandboxPaths](../Configuration-Reference/appsettingsjson.md#staticfilessandboxpaths) |
| The address in password reset links can be set in the configuration. | 3.1116.0 | Set `IdentityOptions:Password:ResetPasswordBaseUrl` in every environment. | [Passwords management](../Fundamentals/Security/passwords-management.md#set-address-for-password-reset-links) |
| Trusted reverse proxies can be listed in the configuration. | 3.1116.0 | If the Platform runs behind a proxy, list its address or network. Test the change first: a missing proxy can make the Backoffice unavailable. | [ForwardedHeaders](../Configuration-Reference/appsettingsjson.md#forwardedheaders) |
| Locking an account ends all its sessions. A lockout after wrong passwords does not end them. | 3.1120.0 | Custom modules that lock users through `UserManager` have to use `IUserLockoutService`. | [Passwords management](../Fundamentals/Security/passwords-management.md#lockout-and-open-sessions) |
| The REST API validates the account when a user is created. | 3.1117.0 | Integrations that create users have to pass roles in the `roles` field and the password in the `password` field. Adding external logins requires an administrator account. | |
| Swagger UI and the REST API documents can be limited to developers. The option is off by default. | 3.1124.0 | If the documentation is on in a public environment, turn the option on. | [Swagger](../Configuration-Reference/appsettingsjson.md#swagger) |

## Modules

The following changes are in the module releases:

| Change | Version | What to check | Details |
| ------ | ------- | ------------- | ------- |
| A sign-in code is valid for five minutes. An expired code returns the `code_expired` error. | MFA 3.1011.0 | Custom frontends have to handle the error and offer a new code. | [Installing and enabling MFA](/platform/user-guide/latest/mfa/enabling-mfa#code-lifetime-and-wrong-codes) |
| Changing roles of an organization or a membership requires `platform:security:update:role` for these roles. Roles outside a whitelist saved in the Platform settings are rejected. | Customer 3.1039.0 | Roles of the users who manage organizations, and both whitelists. An integration that updates a membership has to send its current roles, because an update without `roles` clears them. | [Managing organization-scoped roles](/platform/user-guide/latest/contacts/managing-organization-roles) |
| Webhooks are sent to public addresses only, and redirects are not followed. Payload fields are set by property names. Saved secrets are shown as `********`. | Webhooks 3.1009.0 | Before the update, add internal receivers to `Webhooks:AllowedInternalHosts`. Replace JSONPath expressions in payload fields with property names. | [Managing webhooks](/platform/user-guide/latest/webhooks/managing-webhooks) |
| Email attachments are read only from the asset storage, public hosts, and the hosts and folders you allow. | Notifications 3.1027.0 | Add internal hosts and local folders to `Notifications:Attachments`. | [Notifications](../Configuration-Reference/appsettingsjson.md#notifications) |
| The `translate` filter of notification templates accepts plain keys only. | Notifications 3.1028.0 | Customized templates. | [Notification templates](/platform/user-guide/latest/notifications/notification-templates) |
| The invoice PDF does not load external resources by default. | Orders 3.1030.0 | Embed images in customized templates or turn on **Allow external resources in invoice PDF**. | [Generating PDFs](../Tutorials-and-How-tos/How-tos/generating-pdfs.md) |
| Names of exported files have a random part. Old export files can be deleted automatically. | Export 3.1010.0 | Integrations have to use the URL from the export result. Turn on **Delete old export files** and delete the files of earlier versions manually. | [Generic Export settings](/platform/user-guide/latest/generic-export/settings) |
| In CSV files of SQL queries, some text values start with an apostrophe. | SQL Queries 3.1012.0 | Systems that read these files. | [Security and upgrade](/platform/user-guide/latest/sql-queries/security-and-upgrade) |
| `PUT /api/sql-queries` updates existing queries only. | SQL Queries 3.1013.0 | Integrations that create queries. Every `SqlQueries.` connection string must use a read-only database account. | [Security and upgrade](/platform/user-guide/latest/sql-queries/security-and-upgrade) |
| Vendor employees can have only the Vendor Owner, Vendor Admin, and Vendor Agent roles. | Marketplace Vendor 3.1003.0 | Roles of vendor employees, customized vendor roles, and integrations with the vendor API. | [Vendor management](/marketplace/user-guide/latest/Operator-portal/Vendors-management/vendor-management) |
| The new Security Posture module scans the installation for security problems and controls risky administrative changes. | Security Posture 3.1100.0 | Install the module if you need it. | [Security Posture](/platform/user-guide/latest/security-posture/overview) |

These module versions require Platform 3.1113.0 or higher, except MFA 3.1011.0 and SQL Queries 3.1012.0, which require 3.1112.0, and Marketplace Vendor 3.1003.0, which requires 3.1095.0.

## xAPI

The following changes are in the xAPI releases:

| Change | Version | What to check | Details |
| ------ | ------- | ------------- | ------- |
| GraphiQL and schema introspection can be limited to developers. The option is off by default. | xAPI 3.1039.0 | If GraphiQL is on in a public environment, turn the option on. If you turn the option on, give credentials to the tools that read the schema. | [GraphiQL](../GraphQL-Storefront-API-Reference-xAPI/graphiql.md#limit-access-to-graphiql) |
| The list of organization contacts returns only the invitation data of people who are not active members. | Profile Experience API 3.1033.0 | Custom frontends that show names in this list. | [OrganizationType](../GraphQL-Storefront-API-Reference-xAPI/Profile/Objects/OrganizationType.md#contacts-without-active-membership) |
| The number of addresses in one request and in one address book is limited. | Profile Experience API 3.1035.0 | Integrations that send more than 100 addresses at once, and address books with more than 1,000 addresses. | [Input validation](../GraphQL-Storefront-API-Reference-xAPI/Profile/overview.md#input-validation) |

<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../security-changes-2026-11">← Security changes in November 2026</a>
    <a href="../../CLI-tools/overview">CLI tools overview →</a>
</div>

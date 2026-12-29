# Manage Sign-in Methods

You can choose how each account may sign in: with a password, through single sign-on (SSO), with a one-time code or with a passkey. For example, you can let an employee sign in only with the company's Microsoft Entra ID account and turn the password off.

## Prerequisites

Before configuring sign-in methods, make sure you have:

* [Virto Commerce Platform, version 3.1123.0 or higher.](https://github.com/VirtoCommerce/vc-platform/releases/tag/3.1123.0)
* Admin AngularJS 3.1107.0 or higher, or [Admin Shell](../admin-shell/overview.md) 3.1111.0 or higher.
* Passkeys module 3.1004.0 or higher, if the [Passkeys](../passkeys/overview.md) module is installed.
* The [permissions](#permissions) for the actions you need.

## View sign-in methods of account

To see how an account may sign in:

1. Click **Security** in the main menu.
1. In the next blade, click **Users**.
1. Select the required account.
1. Click the **Sign-in methods** widget:

    ![Sign-in methods widget in Admin Shell](media/sign-in-methods-widget-admin-shell.png){: style="display: block; margin: 0 auto;" }

The list shows the methods available in your installation: **Password**, the configured SSO providers, **OTP** and **Passkeys**. **OTP** and **Passkeys** come from the [OTP](../otp/overview.md) and [Passkeys](../passkeys/overview.md) modules.

![Sign-in methods in Admin Shell](media/sign-in-methods-admin-shell.png){: style="display: block; margin: 0 auto;" }

Each method has a switch and a label:

| Label | Meaning |
| --- | --- |
| **Default** | The method follows the default of the account type. Without a configured default, it is on. |
| **Custom** | The method was turned on or off for this account, and the default does not apply. |

!!! note
    On the Frontend, a method also has to be on in the store. See [Authentication modules](../authentication-overview.md).

## Turn method on or off

To change the methods of an account:

1. Open the **Sign-in methods** widget of the account.
1. Switch the required methods on or off.
1. Click **Save** in the toolbar.
1. If you turned a method off, confirm the change.

Before you turn **Password** off for an employee, make sure they can sign in another way, for example with a working SSO provider. **OTP** works only for customers on the Frontend.

The changes are applied when you save them. Turning a method off signs the user out everywhere, and turning **Password** off also removes the password:

![Password turned off for account](media/sign-in-methods-password-off.png){: style="display: block; margin: 0 auto;" }

To let the user sign in with a password again, switch **Password** on, save the changes, and then [give the user a new password](#give-user-new-password).

To return all methods to the defaults of the account type, click **Reset to defaults** and then **Save** in the toolbar.

When a method is off:

* A sign-in with this method is refused, and the [sign-in log](sign-in-log.md) shows the reason. If **Password** is off, the user sees the same message as for a wrong password.
* If **Password** is off, integrations cannot use the account with Basic authentication or request access tokens with its password.
* If **Password** is off, a password reset request for the account does not send an email.
* If all methods are off, the account can be used only with [API keys](api-key.md).

## Give user new password

An administrator does not choose a permanent password for another user. The **Change password** command has been removed from the account. Use one of the following commands instead. In Admin Shell, they are next to the **Password** method. In Admin AngularJS, they are in the toolbar of the **Sign-in methods** blade.

| Command | Result |
| --- | --- |
| **Send set-password link** | The user gets an email with a link and sets their own password. The account needs an email address. By default, one link per minute can be sent. Not available for customer accounts: customers reset their password on the Frontend. |
| **Set temporary password** | You set a password and pass it to the user. The user must change it at the next Backoffice sign-in. |

Both commands are available while **Password** is on. You cannot use them for your own account.

!!! note
    If your installation does not allow administrators to change passwords, **Set temporary password** is not available. Send a link instead.

## Remove sign-in keys

To remove a linked SSO account or a passkey of a user:

1. Open the **Sign-in methods** widget of the account.
1. Click **Unlink** next to the SSO account, or **Revoke** next to the passkey.
1. Confirm the action.

The key is removed, and the user is signed out everywhere.

!!! note
    An unlinked SSO account can be linked again the next time the user signs in with that provider. To stop SSO sign-in for the account, turn the method off.

## Change your own sign-in methods

In your own profile, you can add and remove your sign-in keys. The last key you can sign in with cannot be removed.

To turn methods of your own account off, open the account in **Users**. You need the `platform:security:update:signInMethods` permission, and at least one method must stay on. You cannot turn a method of your own account back on, unless you are an administrator.

## Accounts without password

**Password** is turned off automatically for the following accounts:

* An account of an employee or an integration created without a password.
* An account of an employee created at the first SSO sign-in.
* During the upgrade to Platform 3.1123.0, an existing account that has no password, is not a customer account and has already signed in.

Customer accounts keep **Password** on, so customers can set a password on the Frontend.

## Permissions

The following permissions control the actions with sign-in methods of other users:

| Permission | Allows |
| --- | --- |
| `platform:security:update:signInMethods` | Turning methods on and off and resetting them to defaults. |
| `platform:security:update:signInKeys` | Sending a set-password link, unlinking SSO accounts and revoking passkeys. |
| `platform:security:update:credentials` | Setting a temporary password, creating a user with a password, changing the user name or email, adding an SSO account, and creating or replacing API keys of another user. |

Each permission can be limited with the **Only for users of these account types** scope. The rules for [accounts that cannot be managed](roles-and-permissions.md#accounts-that-cannot-be-managed) also apply. Without these permissions, the list is read-only.

!!! warning
    The upgrade does not change your roles. A role that has only `platform:security:update` can no longer set passwords, change user names and emails, or create and replace API keys of other users. If your support team needs these actions, add `platform:security:update:credentials` to its role and select the account types it works with.

## Set defaults for account types

The default of each method can be set per account type in the Platform configuration. For example, **Password** can be off by default for managers. Ask your development team to change the `SignInMethodDefaults` section.

![Readmore](media/readmore.png){: width="25"} [Sign-in method defaults reference](/platform/developer-guide/latest/Configuration-Reference/appsettingsjson#signinmethoddefaults)

<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../managing-users">← Managing user accounts</a>
    <a href="../roles-and-permissions">Managing roles and permissions →</a>
</div>

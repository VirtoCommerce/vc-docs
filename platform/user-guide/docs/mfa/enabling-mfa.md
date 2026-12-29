# Install and Enable MFA

Install the MFA module the same way as [other modules](/platform/user-guide/latest/modules-installation).

## Prerequisites

Before configuring the module, make sure you have:

* [Virto Commerce Platform, version 3.1097.0 or higher.](https://github.com/VirtoCommerce/vc-platform/releases/tag/3.1097.0)
* [MFA module, version 3.1006.0 or higher.](https://github.com/VirtoCommerce/vc-module-mfa/releases/tag/3.1006.0)
* An email for every user the module applies to. The email does not have to be confirmed: the code is sent to it anyway, and entering the code confirms it.
* Lockout enabled for every user the module applies to. See [Users with lockout disabled](#users-with-lockout-disabled).

!!! note
    MFA module versions before 3.1006.0 send the code only to a confirmed email.

## Enable MFA globally

To require the code for every Backoffice sign-in, and for every password sign-in that does not name a store:

1. Click **Settings** in the main menu.
1. In the search field of the next blade, type **Multi-factor authentication** to find the settings related to the module.
1. Turn the **Multi-factor authentication** option on.
1. Click **Save** in the toolbar.

Backoffice and storeless sign-ins now require a one-time code sent by email, in addition to the password.

!!! note
    Starting with Platform 3.1108.0, a Platform that runs in Production mode has this setting on by default, unless an administrator saved another value. Email sending must work, and administrators need real email addresses. See [Production and Development modes](/platform/developer-guide/latest/Getting-Started/production-and-development-modes).

## Configure MFA for your store

To set a store's own mode:

1. Click **Stores** in the main menu.
1. In the next blade, select your store.
1. In the next blade, click the **Settings** widget.
1. In the search field of the next blade, type **Multi-factor authentication** to find the setting related to the module.
1. Select one of the following modes for multi-factor authentication:

    | Mode | Description |
    | --- | --- |
    | Use global setting | Follows the global **Multi-factor authentication** setting. |
    | Enabled | Requires the code from every customer of the store. |
    | Disabled | Does not require the code from the store's own customers. Backoffice accounts, and sign-ins without a store or to a store in another mode, still follow the global setting. |
    | AdminManaged | Requires the code only from the users and organizations an administrator sets to Required. |
    | CustomerChoice | Requires the code from the users and organizations with their mode set to **Enabled** or **Required**. Customers and organization maintainers turn it on and off for themselves on the [Frontend](/storefront/user-guide/latest/account/security#multi-factor-authentication). <br> ![Customers' choice](media/customer-choice.png){: style="display: block; margin: 0 auto;" }

1. Click **OK**, then **Save** in the toolbar to save the changes.

Your modifications have been applied.

### Assign MFA mode to users in admin managed and customer choice stores

In an **AdminManaged** or **CustomerChoice** store, an administrator sets the mode of a specific user or organization instead of the whole store:

1. Click **Security** in the main menu.
1. In the next blade, click **Users**.
1. Open the account the mode applies to.
1. Click the **Multi-factor authentication** widget.
1. Select one of the following modes: 

    | Mode | Description |
    | --- | --- |
    | Off | Not required in either an AdminManaged or a CustomerChoice store. The default. |
    | Enabled | Not required in an AdminManaged store. Required in a CustomerChoice store, where the customer can still turn it off in the Frontend. |
    | Required | Required in both an AdminManaged and a CustomerChoice store. Only an administrator can set it, and the Frontend cannot turn it off. |

    The blade also lists every store, whether the sign-in needs the code there, and why.

    !!! note
        A user's own mode has no effect while their organization's mode requires the code: the organization's requirement comes first, and the [Frontend](/storefront/user-guide/latest/account/company-info) hides the user's own switch. A user or organization mode only applies in a store set to AdminManaged or CustomerChoice; a store in any other mode, or a sign-in without a store, ignores it and follows its own mode or the global setting instead.

1. Click **Save** in the toolbar.

![MFA for users](media/enabling-mfa-for-user.png){: style="display: block; margin: 0 auto;" }

For example, after selecting **Required**, the [Frontend](/storefront/user-guide/latest/account/security#multi-factor-authentication) shows two-factor authentication as enabled for the user:

![MFA enabled on the Frontend](media/mfa-enabled-frontend.png){: style="display: block; margin: 0 auto;" }

### Users with lockout disabled

A user with lockout disabled cannot complete a sign-in that requires the code. The user's **Multi-factor authentication** blade shows a warning, but you can still save any mode.

New accounts have lockout enabled by default, and it cannot be changed in the Backoffice. If the blade shows the warning, ask your development team to enable lockout for the account before you require the code.

On the Frontend, a user with lockout disabled cannot turn the code on or off for themselves or for their organization.

## Turn on MFA for new users by default

You can give every new user an MFA mode when their account is created, so customers are protected from their first sign-in. The mode is set at registration, invitation, or creation in the Backoffice or through the API. Existing users are not affected, and an administrator can change a new user's mode later, like any [user mode](#assign-mfa-mode-to-users-in-admin-managed-and-customer-choice-stores).

Before configuring the default mode, make sure you have:

* [MFA module, version 3.1012.0 or higher.](https://github.com/VirtoCommerce/vc-module-mfa/releases/tag/3.1012.0)

To set the default mode for all new users:

1. Click **Settings** in the main menu.
1. In the search field of the next blade, type **Default MFA mode for new users**.
1. Select one of the following modes:

    | Mode | Description |
    | --- | --- |
    | Off | No mode is set. The default. |
    | Enabled | In a **CustomerChoice** store, the user enters the code at sign-in and can turn it off on the [Frontend](/storefront/user-guide/latest/account/security#multi-factor-authentication). |
    | Required | In an **AdminManaged** or **CustomerChoice** store, the user enters the code at sign-in and cannot turn it off. |

1. Click **Save** in the toolbar.

To set a different default for one store:

1. Click **Stores** in the main menu.
1. In the next blade, select your store.
1. In the next blade, click the **Settings** widget.
1. In the search field of the next blade, type **Default MFA mode for new users**.
1. Select **Use global setting**, **Off**, **Enabled** or **Required**. **Off** sets no mode, even when the global setting is on.
1. Click **OK**, then **Save** in the toolbar.

New users of the store now get the selected mode. For example, a customer who registers in a **CustomerChoice** store with the **Enabled** default is asked for a code at the first sign-in, and sees two-factor authentication turned on in their account:

![MFA on for a new user](media/new-user-mfa-on-frontend.png){: style="display: block; margin: 0 auto;" }

The user's mode matters only where the store reads it. Stores in the **Use global setting**, **Enabled** or **Disabled** mode, and the Backoffice sign-in, ignore it.

!!! warning
    Email verification does not have to be on: the sign-in code confirms the email. A user who mistypes their email at registration cannot sign in, because the code goes to the wrong address. An administrator can correct the email in the Backoffice.

!!! note
    MFA module versions 3.1009.0 to 3.1011.0 had a store setting, **Enable MFA for new users by default**, which set the **Enabled** mode for new users of a **CustomerChoice** store. Version 3.1012.0 replaces it with **Default MFA mode for new users** and does not migrate the value. After the upgrade, select **Enabled** in the store's **Default MFA mode for new users** for every store where the old setting was on.

## Code lifetime and wrong codes

In the MFA module 3.1011.0 and higher, a sign-in code has a limited lifetime. By default, it is valid for five minutes after it is sent, and the email tells the user how long it works. This version requires Platform 3.1112.0 or higher.

When a user enters an expired code, the sign-in page asks them to request a new one. An expired code does not count as a wrong code.

![Expired code in the Backoffice](media/mfa-code-expired.png){: style="display: block; margin: 0 auto;" }

By default, the user has to wait after three wrong codes, up to 10 minutes. The sign-in page shows the remaining time. Wrong codes also count toward the account lockout.

The lifetime and the number of attempts are set in the Platform configuration. See the [MFA settings reference](/platform/developer-guide/latest/Configuration-Reference/appsettingsjson#multifactorauthentication).

!!! note
    If you customized the email template of the sign-in code, add `{{ expires_in_minutes }}` to it to show the lifetime. A custom frontend has to handle the `code_expired` error.

## Recover locked-out administrator

If an administrator can no longer sign in because of MFA, ask your development team to set `MultiFactorAuthentication:DisableEnforcement` to `true` in the Platform configuration and restart the Platform. Once the account or the settings are fixed, ask them to remove the switch.

!!! note
    The switch does not help a user whose own `TwoFactorEnabled` flag is on: the Platform always requires the code from them. If such a user has a wrong email, another administrator must correct it.

![Readmore](media/readmore.png){: width="25"} [MFA settings reference](/platform/developer-guide/latest/Configuration-Reference/appsettingsjson#multifactorauthentication)

<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../overview">← MFA module overview</a>
    <a href="../../passkeys/overview">Passkeys module overview →</a>
</div>
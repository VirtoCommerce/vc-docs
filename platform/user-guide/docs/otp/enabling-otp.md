# Install and Enable OTP Sign-In

Install the OTP module the same way as [other modules](/platform/user-guide/latest/modules-installation).

## Prerequisites

Before configuring the module, make sure you have:

* [Virto Commerce Platform, version 3.1091.0 or higher.](https://github.com/VirtoCommerce/vc-platform/releases/tag/3.1091.0) OTP module 3.1004.0 requires version 3.1107.0 or higher.
* [OTP module, version 3.1003.0 or higher.](https://github.com/VirtoCommerce/vc-module-otp/releases/tag/3.1003.0)
* [Customer module.](https://github.com/VirtoCommerce/vc-module-customer)
* [Notifications module, version 3.1018.2 or higher.](https://github.com/VirtoCommerce/vc-module-notification) OTP module 3.1004.0 requires version 3.1024.0 or higher. Email sending must be configured.
* [Store module, version 3.1013.0 or higher.](https://github.com/VirtoCommerce/vc-module-store)
* [Frontend, version 2.63.0 or higher.](https://github.com/VirtoCommerce/vc-frontend/releases/tag/2.63.0)

OTP sign-in is on by default for every store once the module is installed.

!!! warning
    Before version 3.1003.0, OTP sign-in was off by default and was turned on in the store's **Settings** widget. That store setting no longer exists, and its values are ignored. After the upgrade, OTP is active in every store until you turn it off in the store's authentication types. The exception is a Platform where the global **Enable OTP sign-in** setting was saved as off: there, OTP stays off in all stores.

## Turn OTP sign-in on or off for a store

To turn OTP sign-in on or off for a store:

1. Click **Stores** in the main menu.
1. In the next blade, select your store.
1. In the next blade, click the **Authentication** widget.
1. In the **Store authentication types** blade, turn **OTP** on or off in the **Is active** column.

    ![Store authentication types](media/enabling-otp.png){: style="display: block; margin: 0 auto;" }

1. Click **Save** in the toolbar to save the changes.

While OTP is active, the sign-in page of the store offers a one-time code sent by email:

![OTP sign-in form](media/otp-sign-in-form.png){: style="display: block; margin: 0 auto;" }

When OTP is off, the sign-in page does not offer the code, and the Platform refuses code requests and codes for that store.

## Turn OTP sign-in off for all stores

To turn OTP sign-in off for the whole Platform:

1. Click **Settings** in the main menu.
1. In the search field of the next blade, type **OTP** to find the setting related to the module.
1. Turn the **Enable OTP sign-in** option off.
1. Click **Save** in the toolbar.

No store now lists OTP in its authentication types, and codes are refused in every store.

## Who can sign in with a code

The following rules apply to OTP sign-in:

* The module signs in existing users only. It does not create accounts.
* A customer can sign in to their own store, or to a store that trusts it.
* Accounts with lockout disabled cannot use OTP sign-in. Wrong codes count toward the account lockout, and a locked account does not receive a code.
* A code works for one sign-in only.
* OTP sign-in does not ask for an additional MFA code.

We recommend OTP module 3.1004.0 or higher. In version 3.1003.0, administrators can also sign in to a store with an emailed code. Starting with version 3.1004.0:

* Only customer accounts can use OTP sign-in. Administrators and accounts that are not linked to a contact do not receive a code.
* If the account's email is not confirmed yet, the first OTP sign-in confirms it, removes the account's password, and ends the account's earlier sessions. The customer can set a new password with password reset.

<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../overview">← OTP module overview</a>
    <a href="../../mfa/overview">MFA module overview →</a>
</div>
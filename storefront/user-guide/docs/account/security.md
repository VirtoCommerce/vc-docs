# Security

In the **Security** section, you can manage the passkeys used to sign in without a password: a fingerprint, face, screen lock, or security key. 

![Readmore](../media/readmore.png){: width="20"} [Passkeys module overview](/platform/user-guide/latest/passkeys/overview)

## Add passkey

To add a passkey:

1. Click **Add passkey**.
1. Confirm with your fingerprint, face, screen lock, or security key.

The passkey appears in the list with its name and creation date, and stays after you reload the page.

![Passkey added](../media/passkey-added.png){: style="display: block; margin: 0 auto;" }

!!! note
    A device that already has a passkey for your account cannot add a second one. Use a different device instead.

## Sign in with passkey

Once you have a passkey, the [sign-in page](../registration_and_signing_in/sign-in.md) offers it as a sign-in option. A passkey works only on the store where you created it.

## Rename or remove passkey

To rename a passkey, click ![Pencil](../media/save-icon.png){: width="20"} next to it and enter a new name. 

To remove a passkey, click ![Trash](../media/trash-icon.png){: width="20"}, then confirm in the dialog.

!!! note
    Your last way to sign in cannot be removed.

## Multi-factor authentication

The **Two-factor authentication** widget shows whether your account needs a one-time email code after your password, in addition to the password itself. 

![Readmore](../media/readmore.png){: width="20"} [Enabling MFA for Storefront](/platform/user-guide/latest/mfa/overview)

If your store lets you choose:

* Click **Turn on** to enable two-factor authentication, 
* Click **Turn off** to disable the change with the one-time code emailed to you.

The widget shows your updated status.

![Two-factor authentication](../media/two-factor-authentication.png){: style="display: block; margin: 0 auto;" }

!!! note
    Your email must be confirmed before you can turn multi-factor authentication on. If an administrator set your account to **Required**, or your organization requires the code, the switch is unavailable and you cannot turn it off yourself.

### Two-factor authentication on by default

Your store can turn on two-factor authentication for every new account. In this case, the widget already shows **On** after you register, and you enter a code from your email at every sign-in:

![Two-factor authentication on for a new account](../media/two-factor-on-by-default.png){: style="display: block; margin: 0 auto;" }

If your store lets you choose, you can still turn it off:

1. Click **Turn off**.
1. Enter the code sent to your email.
1. Click **Confirm**.

![Code to turn off two-factor authentication](../media/two-factor-turn-off-code.png){: style="display: block; margin: 0 auto;" }

The widget shows that two-factor authentication is off, and the next sign-in needs only your password.

!!! warning
    The code is sent to the email you entered at registration. If you mistype your email, you cannot sign in. Contact your store administrator to correct it.

<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../change-password">← Change password</a>
    <a href="../addresses">Addresses →</a>
</div>
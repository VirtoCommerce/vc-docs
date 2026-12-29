# Overview

Virto Commerce supports several ways for a user to sign in beyond a plain password. 

![Authentication types and modes](media/authetication-types-modes.png){: style="display: block; margin: 0 auto;" }

Each way is delivered as its own module, and each is configured differently:

* [Google SSO](google-sso/overview.md) and [Entra ID (previously Azure AD)](azure-ad/overview.md): sign in with an existing Google or Microsoft Entra ID account.
* [Passkeys](passkeys/overview.md): sign in with a fingerprint, face, screen lock, or security key instead of a password.
* [OTP](otp/overview.md): sign in with a one-time code emailed to the user instead of a password.
* [MFA](mfa/overview.md): require a one-time code as a second factor after a correct password.

!!! note
    Google SSO, Azure AD, Passkeys, and OTP replace the password at sign-in. You turn each of them on or off per store in the **Authentication** widget. OTP is listed there starting with OTP module 3.1003.0. MFA doesn't replace the password: it adds a code after it, and is also configured in its own settings.

## Sign-in methods of one account

Starting with Platform 3.1123.0, you can also turn sign-in methods on or off for a single account. On the Frontend, a user can sign in with a method only if it is on both in the store and in the account.

![Readmore](media/readmore.png){: width="25"} [Managing sign-in methods](security/sign-in-methods.md)

<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../file-system/overview">← File System Assets module overview</a>
    <a href="../google-sso/overview">Google SSO module overview →</a>
</div>


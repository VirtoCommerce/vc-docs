# Overview

The **OTP** module lets a customer sign in to the Frontend with a one-time passcode instead of a password.

[![Source code](media/source_code.png)](https://github.com/VirtoCommerce/vc-module-otp)

[![Latest release](media/latest_release.png)](https://github.com/VirtoCommerce/vc-module-otp/releases)


## Key features

* Turned on or off for each store in its [authentication types](enabling-otp.md#turn-otp-sign-in-on-or-off-for-a-store), next to the password and other sign-in methods.
* Can be [turned off for all stores](enabling-otp.md#turn-otp-sign-in-off-for-all-stores) with one Platform setting.
* The one-time code is delivered through the Notifications module, over an already-configured notification channel.

The diagram below shows the OTP module dependencies:

![OTP module dependencies](media/key-entities.png){: style="display: block; margin: 0 auto;" }


<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../../azure-ad/overview">← Azure AD module overview</a>
    <a href="../enabling-otp">Installing and enabling OTP sign-in →</a>
</div>
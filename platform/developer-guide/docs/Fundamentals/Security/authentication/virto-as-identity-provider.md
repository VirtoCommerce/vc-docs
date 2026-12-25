# Use Virto Commerce as Identity Provider

You can register Virto Commerce as an identity provider as follows:

1. In the main menu, click **Security**.
1. In the next blade, click **OAuth applications**. 
1. In the next blade, click **Add** in the toolbar.
1. Configure the following fields:

    ![Adding OAuth application](media/OAuth-settings.png){: style="display: block; margin: 0 auto;" }

1. Click **OK** to save the changes.

Your new app appears in the OAuth applications list.

![Readmore](media/readmore.png){: width="25"} [OAuth application fields](https://docs.virtocommerce.org/platform/user-guide/security/oauth-applications/#fields)

## First-time login with Virto

To log in using the Virto authentication provider for the first time:

1. Click **Virto** on the login page.

    ![Virto login](media/click-virto.png){: style="display: block; margin: 0 auto;" }

1. The consent page shows which application asks for access, for which account, and what it will be able to do. For example:

    * **Know who you are**: Your user ID, name, and username.
    * **See your email address**: Your email address.

1. Click **Allow**. If you click **Cancel**, nothing is shared with the application.

    ![Readmore](media/readmore.png){: width="25"} [Consent page](oauth-sign-in-and-consent.md#consent-page)

1. You will see an **Access denied** notification:

    ![Access denied](media/access-denied.png){: style="display: block; margin: 0 auto;" width="600"}

This message means that you are logged in, but you will not be able to perform until an administrator assigns you the required roles. 


<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../oidc">← OpenID Connect </a>
    <a href="../oauth-sign-in-and-consent">OAuth sign-in and consent →</a>
</div>

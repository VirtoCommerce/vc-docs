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

## One sign-in for the portal and your connected apps

Virto Commerce has a built-in OpenID Connect sign-in server. Register a third-party app, such as a product configurator, and a customer who is signed in to Frontend can open it with the same account, without entering a password again. This uses the Frontend sign-in page for app requests, available from Virto Frontend 2.59.0.

### Set up the Frontend sign-in page

1. In the Platform configuration, set `Authorization:OAuthLoginPath` to `/oauth/authorize`. If people also sign in to apps through the Platform host, [list that host](oauth-sign-in-and-consent.md#sign-in-page) in `OAuthLoginPaths`.
1. Route `/connect`, `/.well-known/openid-configuration`, and `/.well-known/jwks` from the Frontend host to the Platform. Leave `/oauth/authorize` with the Frontend.

### Register a web app

1. Open **Security** --> **OAuth applications** and click **Add**.
1. Fill in the fields:

    | Field | Value |
    | --- | --- |
    | **Display name** | The name customers see. |
    | **Client ID** | The ID the app sends. |
    | **Client type** | **Confidential**, for an app that keeps its secret on a server. |
    | **Application type** | **Web** |
    | **Consent** | **Implicit** for your own trusted app, so customers are never asked. **Explicit** for other apps, so customers allow access once. |
    | **Require PKCE** | On, if the app supports it. |
    | **Grant types** | **Authorization code**. Add **Refresh token** if the app needs to renew access without a new sign-in. |
    | **Scopes** | **profile**, and **email** if the app needs it. |
    | **Redirect URIs** | The callback address from the documentation of the app. |

1. Copy the client secret. It is shown only once.
1. Save the application.
1. In the app, enter the Frontend address as the OpenID Connect issuer, then the client ID and the secret.

To check the setup, sign in to Frontend and open the app in the same browser.

<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../oidc">← OpenID Connect </a>
    <a href="../oauth-sign-in-and-consent">OAuth sign-in and consent →</a>
</div>

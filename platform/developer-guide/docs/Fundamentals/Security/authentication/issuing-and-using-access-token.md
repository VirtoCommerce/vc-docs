# Issue and Use Access Token

The Virto Commerce OAuth 2.0 service provides the following authentication flows:

*   [Client credentials](https://oauth.net/2/grant-types/client-credentials/): Creates a token for an API client.
*   [Password flow](https://oauth.net/2/grant-types/password): Creates a token through the user login credentials; used by operations scoped to a specific user session.
*   [Refresh token flow](https://oauth.net/2/grant-types/refresh-token/): Refreshes an access token.

A module can add further grant types beyond these three, for example the OTP module's one-time passcode sign-in.

![Readmore](../media/readmore.png){: width="25"} [Adding a custom grant type](../extensions/adding-custom-grant-type.md)
    
## Resource owner password credential flow

To obtain an access token through the password flow, you need to provide the username and unencrypted password of the existing user. The returned access token can be used for consuming API resources on behalf of the user with all applied permissions to this user account.

```json
POST http://{platform_host}/connect/token HTTP/1.1
Content-Type: application/x-www-form-urlencoded

grant_type=password&username=johndoe&password=A3ddj3w&scope=offline_access
```

```json
HTTP/1.1 200 OK
Content-Type: application/json;charset=UTF-8
Cache-Control: no-store
Pragma: no-cache

{
  "access_token": "eyJhbGciOiJSUzI1NiIsImtpZCI6IjQ0NjQ2...",
  "token_type": "Bearer",
  "expires_in": 1799,
  "refresh_token": "eyJhbGciOiJSU0EtT0FFUCIsImVuYyI6..."
}
```

The issued access token life time is controlled by the `Authorization:AccessTokenLifeTime` setting, the default value being one hour.<!---Add link to settings-->

!!! note "Store-bound accounts"
    When the user's login account is bound to a specific store, the password grant must include the `storeId` form parameter, for example `storeId=B2B-store`. Without it, the grant fails with `400 invalid_grant`.

## Client credentials flow (recommended for machine-to-machine communication)

Virto Commerce Platform authenticates and authorizes the app rather than a user. For this scenario, typical authentication schemes, such as username/password or social media credentials do not make sense.

Instead, Virto Commerce apps use the Client Credentials Flow (defined in [OAuth 2.0 RFC 6749, section 4.4](https://tools.ietf.org/html/rfc6749#section-4.4)), which enables passing along their Client ID and Client Secret for authentication to get a token.

To create a new OAuth app for this flow:

1. Sign in to the back office as an administrator.
1. Open **More --> Security --> OAuth Application** and click **Add** in the screen toolbar.
1. In **Grant types**, select **Client credentials**.
1. Save the application.

Starting with Platform 3.1100.0, a new OAuth app saved without grant types no longer gets the client credentials grant. It gets only the authorization code and refresh token grants. A script that creates a server-to-server client through `POST api/platform/oauthapps` must send the `gt:client_credentials` permission. Applications created before this version keep their permissions.

!!! warning
	A token issued through the client credentials flow acts as an administrator without a user, with no permissions or scope assignments supported. This applies only to OAuth apps with the client credentials grant. To create API apps that have limited permissions or scopes to resources, use Password Flow instead (see above).

!!! note "Who can save client credentials apps"
	Starting with Platform 3.1106.0, only an administrator can create or change an OAuth app with the client credentials grant. This includes adding the grant to an app, removing it, and any other change to an app that has it. Other users get `403` with a message that explains the rule. Deleting an app still needs only the `platform:security:oauth_applications:delete` permission.

	Saving a new OAuth app also needs the `platform:security:oauth_applications:create` permission. Changing an existing app needs only `platform:security:oauth_applications:update`. A script that creates apps with only the update permission now gets `403`.

To obtain an access token through the client credentials flow, issue the following request to the authentication service, providing your `client_id` and `client_secret` via post request body:

```
POST http://{platform_host}/connect/token
Content-Type: application/x-www-form-urlencoded

grant_type=client_credentials&client_id=s6BhdRkqt3&client_secret=gX1fBat3bV
```

```json
HTTP/1.1 200 OK
Content-Type: application/json;charset=UTF-8
Cache-Control: no-store
Pragma: no-cache

{
  "access_token":"2YotnFZFEjr1zCsicMWpAA",
  "token_type":"bearer",
  "expires_in":3600
}
```

### Refresh token flow

To obtain an access token through the refresh token flow, you need to provide the OAuth client credentials, as well as the refresh token:

```
POST http://{platform_host}/connect/token
Content-Type: application/x-www-form-urlencoded

grant_type=refresh_token&refresh_token={token}&scope=offline_access
```

```json
{
  "access_token": "eyJhbGciOiJSUzI1NiIsImtpZCI6IjQ0NjQ2Qj...",
  "token_type": "Bearer",
  "expires_in": 1800,
  "scope": "offline_access",
  "refresh_token": "eyJhbGciOiJSU0EtT0FFUCIsImVuYyI6IkEyNT..."
}
```

The issued access refresh token life time is controlled by the `Authorization:RefreshTokenLifeTime` setting with the default value of 14 days.<!---Add link to auth settings-->

### Use access token

Upon successful completion of an authorization flow, the OAuth 2.0 service will return an access token.

Use the access token in the Authorization header of all requests to Virto API as follows:

```
POST http://{platform_host}/api/{some_resource}
Authorization: Bearer {accesstoken}
```


<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../../authentication/overview">← Authentication overview </a>
    <a href="../access-token-and-cookie-mixed-auth">Access token and cookie mixed authentication →</a>
</div>

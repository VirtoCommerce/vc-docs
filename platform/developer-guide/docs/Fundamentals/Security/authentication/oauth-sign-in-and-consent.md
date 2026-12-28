# OAuth Sign-in and Consent

An interactive client, such as an AI agent or a mobile app, gets a token for a user through the authorization code flow with PKCE:

1. The client opens `/connect/authorize` in a browser.
1. The user signs in on the [sign-in page](#sign-in-page).
1. The user allows access on the [consent page](#consent-page).
1. The Platform returns the user to the redirect URI of the client with an authorization code.
1. The client exchanges the code for an access token and a refresh token at `/connect/token`.

An administrator registers the client in [OAuth applications](https://docs.virtocommerce.org/platform/user-guide/security/oauth-applications/), or the client [registers itself](#clients-that-register-themselves).

## Sign-in page

By default, the user signs in on the built-in login page of the Platform. Two settings send users to a page of a front-end application instead:

* `Authorization:OAuthLoginPath`: the path used on every host that is not listed in `OAuthLoginPaths`.
* `Authorization:OAuthLoginPaths`: hosts with their own path, available from Platform 3.1096.0. A host without a `Path` uses the built-in login page.

```json title="appsettings.json"
"Authorization": {
  "OAuthLoginPath": "/oauth/authorize",
  "OAuthLoginPaths": [
    { "Host": "admin.example.com" },
    { "Host": "vendors.example.com", "Path": "/vendor/sign-in" }
  ]
}
```

!!! note
    If `OAuthLoginPath` is set for the Frontend and agents also sign in to the back office, list the Platform host without a path. Otherwise, back-office users are sent to a page that exists only on the Frontend and get `404`.

To choose the page in code, for example, by the URLs of stores, replace the `IOAuthLoginPathProvider` service.

### Host sign-in page in front-end application

The page at the login path receives the `returnUrl` parameter, signs the user in, and passes the session to the Platform:

1. Send `GET /connect/session` with the access token of the user in the `Authorization: Bearer` header. The answer is `{ "requestToken": "..." }`.
1. Send `POST /connect/session?returnUrl=<returnUrl>` with the same `Authorization` header, the `RequestVerificationToken: <requestToken>` header, and the `Origin` of the page. The answer is `204`.
1. Open `returnUrl` in the browser. The user sees the consent page.

Pass `returnUrl` exactly as received. The session is valid only for this URL and for 5 minutes at most.

## Consent page

Starting with Platform 3.1096.0, the consent page shows in plain words who asks for access, for which account, and what the client will be able to do:

![Consent page](media/oauth-consent-page.png){: style="display: block; margin: 0 auto;" }

| Requested | Text on the page |
| --- | --- |
| A resource, such as an MCP endpoint | **Work with your permissions** |
| `openid` or `profile` | **Know who you are** |
| `email` | **See your email address** |
| `roles` | **See your roles** |
| `offline_access` | **Stay signed in** |
| Another scope | The display name and description of the scope. |

The page also shows where the user goes after **Allow**. **Technical details** shows the client ID, resources, redirect URI, and scopes. **Cancel** returns `access_denied` to the client.

The **Consent** field of the OAuth application defines when the page is shown:

| Consent | When the page is shown |
| --- | --- |
| Explicit | When the user has not allowed this client yet, or when the client requests it with `prompt=consent`. |
| Systematic | At every sign-in. |
| Implicit | Never. |
| External | Never. The client works only for users an administrator authorized. |

The page cannot be shown in a frame, whatever the `SecurityHeaders` settings are.

## Clients that register themselves

Starting with Platform 3.1100.0, an AI agent can connect to an MCP endpoint without an OAuth application created by an administrator. The Platform supports two ways from the MCP authorization specification:

| Way | Client ID | Default |
| --- | --- | --- |
| Client ID metadata document | The HTTPS URL of a JSON document published by the client. | On |
| Dynamic client registration (RFC 7591) | Issued by `POST /connect/register`. | Off |

The server metadata at `/.well-known/openid-configuration` tells clients which ways are available. It contains `client_id_metadata_document_supported` and, when dynamic registration is on, `registration_endpoint`.

### Access of self-registered clients

A self-registered client gets limited access, whatever it asks for:

* It is a public client. PKCE with `S256` is required.
* The user must allow it for each resource. A client that returns to an app on the computer of the user asks at every sign-in.
* It can use only the authorization code and refresh token grants.
* It can get a token only for a resource that allows self-registered clients and is listed in `Authorization:Resources`. For MCP endpoints, see [MCP configuration](../../MCP/configuration.md#self-registered-agents).
* The Platform accepts its token only at the path of this resource, for example, **/admin/mcp**. The REST API refuses the token.

The consent page warns the user that the client registered itself:

![Consent page of a self-registered client](media/consent-page-self-registered.png){: style="display: block; margin: 0 auto;" }

### Metadata documents

When a client uses a metadata document, the Platform fetches it at sign-in and checks that:

* The client ID is an HTTPS URL of 100 characters at most, with a path.
* The `client_id` in the document is the same URL.
* The redirect URI of the request is listed in the document. A loopback redirect URI without a port accepts any port.
* The document has no client secret, and `token_endpoint_auth_method` is `none` or missing.

The document is fetched only from public addresses, and redirects are not followed. The client appears in **OAuth applications** when a user first allows it. If the redirect URIs in the document change, the Platform revokes all consents and tokens of the client, and the users allow it again.

### Configuration

The values below are the defaults:

```json title="appsettings.json"
"Authorization": {
  "ClientRegistration": {
    "ClientIdMetadataDocuments": {
      "Enabled": true,
      "AllowedHosts": [],
      "MaxCacheLifetime": "01:00:00",
      "MinCacheLifetime": "00:05:00",
      "Timeout": "00:00:05",
      "MaxDocumentSize": 5120,
      "AllowLoopbackInDevelopment": false
    },
    "DynamicRegistration": {
      "Enabled": false
    }
  }
}
```

![Readmore](media/readmore.png){: width="25"} [Authorization settings](../../../Configuration-Reference/appsettingsjson.md#authorization)

To allow agents of selected sites only, list their hosts in `AllowedHosts`, for example, `[ "claude.ai" ]`. To require an administrator to register every client, set `ClientIdMetadataDocuments:Enabled` to `false`.

!!! note
    Turning a way off also stops the clients that registered with it. They cannot sign in or refresh their tokens. Access tokens issued before keep working at their resource until they expire.

!!! warning
    With dynamic registration on, anyone can register a client. Turn it on only for agents that do not support metadata documents.

To change the rules in code, replace one of these services in `Module.Initialize`:

| Service | What it decides |
| --- | --- |
| `IClientMetadataValidator` | Which metadata a client may give. |
| `ISelfRegisteredClientFactory` | The type, permissions, and requirements of the created application. |
| `IClientIdMetadataDocumentResolver` | How a document is fetched and cached. |
| `IDynamicClientRegistrationService` | How a dynamic registration request becomes a client. |

## Revoke access

To revoke access:

* For one user, use [Connected agents](https://docs.virtocommerce.org/platform/user-guide/mcp/connected-agents/#disconnect-agent) of the MCP module.
* For all users, delete the client in **OAuth applications**. A client with a metadata document can register again at the next sign-in.
* To block one self-registered client for good, delete it and create an application with the same client ID and no redirect URI. An application created by an administrator takes precedence over the document.

## Troubleshooting

| Symptom | Cause |
| --- | --- |
| `404` at `/oauth/authorize` on the Platform host. | `OAuthLoginPath` is set, and the Platform host is not listed in `OAuthLoginPaths`. |
| `invalid_target` in the token request. | The resource is not in `Authorization:Resources`, or the client is not allowed to use it. |
| `invalid_target` in the authorization request of a self-registered client. | The request does not name a resource. |
| **The specified 'client_id' is invalid**. | The metadata document cannot be used. The Platform logs the reason as a warning. |
| **This page expired, so nothing was allowed yet** on the consent page. | The page was open too long. Choose again. |


<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../virto-as-identity-provider">← Virto as identity provider</a>
    <a href="../../authorization/overview">Authorization overview →</a>
</div>

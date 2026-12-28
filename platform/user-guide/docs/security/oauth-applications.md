# Manage OAuth Applications

An OAuth application lets an external client get access tokens from the Platform. The client can be an AI agent, a mobile or desktop app, a website that uses Virto Commerce for sign-in, or a server that calls the API.

The fields described here are available in both back offices with the following versions:

* Admin Shell 3.1094.0 and higher.
* The classic back office with the Admin AngularJS module 3.1096.0 and higher.

## View applications

To view the applications:

1. In the main menu of the classic back office, click **Security**. In Admin Shell, click **Settings**, then **Security**.
1. Select **OAuth applications**.

    ![OAuth applications](media/oauth-applications-list.png){: style="display: block; margin: 0 auto;" }

In Admin Shell 3.1097.0 and higher, the **Registration** column marks the applications that [registered themselves](#self-registered-applications). Use the filter to show only these applications or only those registered by an administrator. The classic back office lists them without the mark.

## Add application

To add an application:

1. In **OAuth applications**, click **Add** in the toolbar.
1. Fill in the [fields](#fields).
1. If the client type is **Confidential**, copy the client secret.

    !!! warning
        The client secret is shown only while you create the application. After you save it, nobody can view or change the secret.

1. Click **Save** in Admin Shell or **OK** in the classic back office.

![OAuth application of an AI agent](media/oauth-application-details.png){: style="display: block; margin: 0 auto;" }

### Fields

| Field | Description |
| --- | --- |
| **Display name** | The name users see on the consent page. |
| **Client ID** | The identifier the client sends to the Platform. Cannot be changed later. |
| **Client type** | **Public**: a client that cannot keep a secret, such as an AI agent, a desktop, mobile, or browser app.<br>**Confidential**: a client that keeps a secret on a server.<br>Cannot be changed later. |
| **Application type** | **Web**: redirect URIs must match exactly.<br>**Native**: a desktop or command-line app. A loopback redirect URI without a port accepts any port. |
| **Consent** | **Explicit**: the user allows the application once.<br>**Implicit**: the user is never asked. Use it only for your own trusted applications.<br>**Systematic**: the user is asked at every sign-in.<br>**External**: only users authorized by an administrator can sign in. Shown only for applications that already have it. |
| **Require PKCE** | Protects the sign-in from a stolen authorization code. Keep it on for public clients. |
| **Grant types** | How the client gets tokens. See [Grant types](#grant-types). |
| **Scopes** | The user data the client may ask for: **email**, **profile**, and **roles**. |
| **Redirect URIs** | The addresses the user returns to after the sign-in. See [Redirect URIs](#redirect-uris). |
| **Post-logout redirect URIs** | The addresses the user returns to after signing out. |
| **Resources** | The MCP endpoints and APIs the client may ask tokens for. See [Resources](#resources). |

### Grant types

Select only the grant types the client needs:

* **Authorization code**: the user signs in on the Platform, and the client works as this user. It needs at least one redirect URI.
* **Refresh token**: the client renews its access without a new sign-in.
* **Client credentials**: a server gets tokens without a user. Only confidential clients can use it.
* **Password**: the client sends the user name and password of the user.

!!! warning
    A token issued with **Client credentials** acts as an administrator. Starting with Platform 3.1106.0, only an administrator can save an application with this grant type.

### Redirect URIs

A redirect URI must meet these rules:

* It is an absolute address without a fragment (`#`).
* It uses HTTPS. HTTP is allowed only for addresses on the computer of the user, such as `localhost` and `127.0.0.1`.
* It does not use a script scheme, such as `javascript`.

These rules apply to new addresses. An address saved earlier is kept.

### Resources

The list shows the MCP endpoints of the installed modules and the addresses from the `Authorization:Resources` setting. Select the endpoint the client connects to. Enter an address that is not in the list in **Other resources**.

The address must match the one entered in the client exactly, including the port. If an endpoint is marked **Not in Authorization:Resources**, no token is issued for it until a system administrator adds the address to the [Platform configuration](https://docs.virtocommerce.org/platform/developer-guide/Configuration-Reference/appsettingsjson/#authorization).

## Register AI agent

Claude Code, Claude Desktop, and claude.ai register themselves, so they need no application. For other agents:

1. Click **Add** in the toolbar.
1. Enter a **Display name** and a **Client ID**. The user enters this client ID in the agent.
1. Set **Client type** to **Public** and **Consent** to **Explicit**. Keep **Require PKCE** on.
1. In **Grant types**, select only **Authorization code** and **Refresh token**.
1. In **Scopes**, select **profile**.
1. In **Redirect URIs**, enter the address of the agent:

    | Agent | Redirect URI |
    | --- | --- |
    | ChatGPT | `https://chatgpt.com/connector_platform_oauth_redirect` |
    | Claude Desktop and claude.ai with a client ID | `https://claude.ai/api/mcp/auth_callback` |
    | VS Code | `http://127.0.0.1:33418` and `https://vscode.dev/redirect` |
    | Claude Code with a client ID | `http://localhost:65111/callback` |

    These addresses belong to the agents and may change. If the sign-in ends with an error page, check the documentation of the agent.

1. In **Resources**, select the MCP endpoint, for example, **MCP: Virto Commerce Back Office**.
1. Save the application and give the client ID and the [MCP address](../mcp/connect-an-agent.md) to the users.

## Self-registered applications

An AI agent can [connect with the MCP address only](../mcp/connect-an-agent.md). The Platform adds such an agent to the list when a user first allows it. This is available from Platform 3.1100.0.

![Self-registered application](media/oauth-application-self-registered.png){: style="display: block; margin: 0 auto;" }

The application is always public, requires PKCE and consent, and can get tokens only for the MCP endpoint it connects to. You can open and delete it, but not change it.

Deleting the application disconnects the agent for all users. The agent can register again at the next sign-in. To disconnect one user only, use [Connected agents](../mcp/connected-agents.md#disconnect-agent). To stop agents from registering themselves, ask a system administrator to change the [configuration](https://docs.virtocommerce.org/platform/developer-guide/Fundamentals/Security/authentication/oauth-sign-in-and-consent/#clients-that-register-themselves).

## Permissions

The following permissions control access to OAuth applications:

| Permission | What the user can do |
| --- | --- |
| `platform:security:oauth_applications:read` | View applications. |
| `platform:security:oauth_applications:create` | Add applications. The update permission is needed as well. |
| `platform:security:oauth_applications:update` | Save applications. |
| `platform:security:oauth_applications:delete` | Delete applications. |


<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../api-key">← Managing API keys</a>
    <a href="../login-on-behalf">Login on behalf of user →</a>
</div>

# Sign In Buyers

[Quickstart](quickstart.md) connects an agent that shops anonymously. This page adds the sign-in, so that the agent can use the prices, organization, carts, and orders of the buyer. The agent uses the same address and tools in both cases.

The Platform signs the buyer in and issues the tokens. The buyer sees the sign-in page of the Frontend. The MCP module checks the token on every request. By default, only agents registered by an administrator can sign buyers in.

## Prerequisites

Before configuring the module, make sure you have:

* The setup from [Quickstart](quickstart.md) completed.
* Frontend 2.59.0 and higher, which contains the `/oauth/authorize` sign-in page.
* Admin Shell 3.1094.0 and higher, or the Admin AngularJS module 3.1096.0 and higher, to register the agent.
* [Redis](configuration.md#checkout-links-on-several-instances), if the Platform runs on several instances.

To set up the sign-in:

1. [Configure the Platform.](#configure-platform)
1. [Register an OAuth client for the agent.](#register-oauth-client)
1. [Connect the agent.](#connect-agent)
1. [Verify the setup.](#verify-setup)

## Configure Platform

1. In **infra/environments.yml**, allow tokens for the MCP endpoint and set the sign-in page:

    ```yaml title="environments.yml"
    platform:
      config:
        Authorization__Resources__0: "https://store.example.com/ucp/mcp"
        Authorization__OAuthLoginPath: /oauth/authorize
    ```

    If `Authorization:Resources` already lists other addresses, add this one with the next index. For several stores, add one address for each store host.

1. Route the OAuth endpoints from the Frontend host to the Platform, in addition to the routes from [Quickstart](quickstart.md#update-virto-cloud-environment):

    ```yaml title="environments.yml"
    paths:
      - path: /ucp
        route: platform
      - path: /.well-known/ucp
        route: platform
      - path: /.well-known/oauth-protected-resource
        route: platform
      - path: /.well-known/openid-configuration
        route: platform
      - path: /connect
        route: platform
    ```

    Leave `/oauth/authorize` with the Frontend.

1. If agents also connect to the back office, [list the Platform host](../Security/authentication/oauth-sign-in-and-consent.md#sign-in-page) in `Authorization:OAuthLoginPaths`.
1. Deploy the environment.

!!! note
    The URL of the store, the address in `Authorization:Resources`, the resource of the OAuth client, and the address in the agent must use the same host. Otherwise, tokens are refused.

## Register OAuth client

Register the agent in the back office, in **Security** --> **OAuth applications**, as described in [Register AI agent](/platform/user-guide/latest/security/oauth-applications/#register-ai-agent). For a shopping agent, use these values:

| Field | Value |
| --- | --- |
| **Display name** | The name buyers see on the consent page. |
| **Client type** | **Public** |
| **Consent** | **Explicit** |
| **Grant types** | **Authorization code** and **Refresh token**. |
| **Scopes** | **profile**. Add **email** only if the agent needs the email of the buyer. |
| **Redirect URIs** | The callback address of the agent. |
| **Resources** | **MCP: Virto Commerce UCP**. If the list shows it with another host, enter `https://store.example.com/ucp/mcp` in **Other resources** instead. |

Give the client ID to the people who set up the agent. A public client has no secret.

## Connect agent

Use one connector for anonymous and signed-in shopping:

* In Claude Desktop and claude.ai, add the connector as in [Quickstart](quickstart.md#add-connector-to-claude-desktop) and enter the client ID in **Advanced settings**.
* In other agents, enter the MCP address, select OAuth authentication, and enter the client ID.

The agent starts the sign-in when it calls `link_buyer_identity`, for example, when the buyer asks to use their account. If the store does not allow anonymous users, the sign-in starts when the agent connects.

## Self-registered agents

Agents that register themselves cannot sign buyers in by default, because the `ucp` scope is closed to them. To open it, set `MCP:Scopes:ucp:AllowSelfRegisteredClients` to `true`. This needs Platform 3.1100.0 and MCP module 3.1002.0 and higher:

```json title="appsettings.json"
"MCP": {
  "Scopes": {
    "ucp": { "AllowSelfRegisteredClients": true }
  }
}
```

![Read more](media/readmore.png){: width="20"} [Self-registered agents in MCP configuration](../MCP/configuration.md#self-registered-agents)

## Verify setup

To verify the setup:

1. Open `https://store.example.com/.well-known/ucp`. The `endpoint` of the services must be `https://store.example.com/ucp/mcp`.
1. Open `https://store.example.com/.well-known/oauth-protected-resource/ucp/mcp`. The `resource` must be the same address, and `authorization_servers` must contain `https://store.example.com/`.
1. Ask the agent to use your account. It must open the sign-in page and then report your name and organization.
1. Ask the agent to add a product to the cart and prepare the checkout. Open the link. The Frontend must show your cart and prices.

The agent appears in [Connected agents](/platform/user-guide/latest/mcp/connected-agents/), where you can end the sign-in of a buyer.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| `invalid_target` in the token request. | The address is listed in `Authorization:Resources` and in **Resources** of the OAuth application. |
| **This client application is not allowed to use the specified resource(s)**. | The OAuth application lists the address in **Resources**. An agent without a client ID needs the scope [opened for self-registered agents](#self-registered-agents). |
| `invalid_scope` | The OAuth application allows the scopes the agent asks for. |
| `401 invalid_token` after the sign-in. | All addresses use the same host, and the store has a URL or `MCP:Scopes:ucp:PublicOrigin` is set. |
| The back-office sign-in page opens instead of the Frontend one. | `Authorization:OAuthLoginPath` is `/oauth/authorize`. |
| The sign-in page does not complete. | `/connect` and `/.well-known/openid-configuration` are routed to the Platform on the Frontend host. |
| `403 buyer_context_mismatch` | The checkout link was opened by another buyer, or the client sent an `X-Buyer-User-Id` or `X-Buyer-Organization-Id` header. |
| The agent keeps using the previous account. | Signing out of the Frontend does not affect the agent. Disconnect the connector and connect it again. |


<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../configuration">← Configuration</a>
    <a href="../web-api">Web API →</a>
</div>

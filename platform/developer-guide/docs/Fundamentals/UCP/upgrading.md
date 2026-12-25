# Upgrade UCP Module

Versions before 3.1011.0 host the `/ucp/mcp` endpoint themselves and take the store from the `UCP` configuration section. Starting with 3.1011.0, the [MCP module](../MCP/overview.md) serves the endpoint, and the store comes from the host of the request. This page describes the steps of the upgrade.

## What stays the same

The address of the MCP endpoint, `/ucp/mcp`, does not change. The registered OAuth applications stay valid as long as the public address of the store is the same. The agents need no changes.

## Before upgrade

1. Check that the environment meets the [requirements](overview.md#dependencies). The minimum Platform version is 3.1096.0 for UCP 3.1011.0 and 3.1097.0 for UCP 3.1012.0 and higher. Before, it was 3.1076.0.
1. If UCP must stay off, set `MCP:Scopes:ucp:Enabled` to `false`.

    !!! warning
        The `UCP.Enabled` setting is removed. Without `MCP:Scopes:ucp:Enabled`, UCP is on after the upgrade, whatever the value of `UCP.Enabled` was.

1. Set **Secure URL** or **URL** of each store to its Frontend host. Outside the Development environment, a Platform without a store URL and without `MCP:Scopes:ucp:PublicOrigin` refuses all buyer tokens with `401 invalid_token`.
1. Check `Authorization:Resources`. It must contain `<store URL>/ucp/mcp` for each store. In earlier versions, `UCP:DefaultStoreId` defined one address for all hosts. Now each store host has its own address and its own token audience. Add the missing addresses to `Authorization:Resources` and to **Resources** of the [OAuth applications](/platform/user-guide/latest/security/oauth-applications/#resources).
1. Check that the store allows anonymous users if buyers must shop without a sign-in. `UCP:AnonymousCatalog` alone is not enough anymore.

## Upgrade

1. Install the MCP module 3.1000.0 or higher together with the new version of UCP. Choose an MCP version that supports your Platform: 3.1000.0 and 3.1001.0 need Platform 3.1096.0, and 3.1002.0 and higher need Platform 3.1100.0 or higher.
1. Restart the Platform.
1. [Verify the endpoint](quickstart.md#verify-endpoint) and, if buyers sign in, [the sign-in](authenticated-buyer-setup.md#verify-setup).
1. Grant `mcp:audit:read` and `mcp:manage` to the people who look after the agents.

## Move configuration

The following keys of the `UCP` section are obsolete. They still work as a fallback, and the Platform logs a warning at startup for each one. Move their values and remove them:

| Obsolete key | Replacement |
| --- | --- |
| `DefaultStoreId` | The URL of the store. For requests to other hosts, `VirtoCommerce:Stores:DefaultStore`. |
| `DefaultCurrency`, `DefaultCultureName` | The default currency and language of the store. |
| `StorefrontOrigin`, `UcpBaseUrl` | The URL of the store. |
| `PublicOrigin` | The URL of the store or `MCP:Scopes:ucp:PublicOrigin`. Until you remove the key, it overrides the URL of every store. |
| `HandoffUrlTemplate` | The `UCP.CheckoutUrlTemplate` [store setting](configuration.md#store-settings). |
| `HandoffTokenTtlMinutes` | The `UCP.CheckoutLinkLifetimeMinutes` store setting. |

`UCP:Observability:EnableApplicationInsightsCompatibilityBridge` is removed, together with the optional dependency on the Application Insights module. UCP now reports its traces and metrics through OpenTelemetry. To keep sending them to Application Insights, install the [Application Insights module](../Logging/application-insights.md) 3.1007.0 or higher and add the [UCP sources and meters](configuration.md#observability) to `OpenTelemetry:Sources` and `OpenTelemetry:Meters`.

## Update REST clients

The REST API at `/ucp/v1/*` now checks tokens by the same rules as the MCP endpoint. Only `/ucp/v1/internal/handoff/restore`, which the Frontend calls, still accepts the Frontend sign-in of the buyer. The rules are:

* The buyer comes only from an OAuth token issued for `<store URL>/ucp/mcp`.
* A request with a back-office cookie, an API key, or basic authentication is anonymous.
* A token issued for another address gets `401 invalid_token`.

Clients that read the discovery profile or track orders also need to check the following changes:

* `/.well-known/ucp` follows version `2026-08-25` of the UCP standard instead of `2026-04-08` and lists only the capabilities of the standard. The `com.virtocommerce.ucp.*` capabilities are no longer there.
* `track_order` accepts `placed_after` and returns the `orders` list next to `order`.
* `continue_url` of a cart is `<store URL>/cart/<cart ID>`.

## Update custom code

If your modules reference UCP packages, check the following:

* `UcpMcpStartup`, `UcpMcpSessionService`, `UcpMcpBuyerAuthenticationMiddleware`, `UcpOAuthMetadataController`, `UcpProtectedResourceMetadata`, `UcpMcpActivityStatusFilter`, and `UcpApplicationInsightsActivityBridge` are removed. The MCP module does their work.
* `UcpOperationAttribute` moved to the `VirtoCommerce.UCP.Core.Attributes` namespace.
* `UcpDiagnostics.McpActivitySourceName` is replaced by `McpDiagnostics.SdkActivitySourceName` from `VirtoCommerce.MCP.Core`.

To add or replace tools of the `ucp` scope, see [Extend existing toolset](../MCP/building-toolsets.md#extend-existing-toolset).


<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../mcp-server">← MCP server</a>
    <a href="../build-and-test">Build and test →</a>
</div>

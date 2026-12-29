# UCP Configuration

UCP takes most of its values from the store. The endpoint is configured with the settings of the [MCP module](../MCP/configuration.md), and only a few keys remain in the `UCP` section.

## Store of request

One Platform serves several stores, each at its own Frontend host. UCP looks for the store of a request in this order:

1. The store of the request host: a match in `VirtoCommerce:Stores:Domains`, then the store whose URL has this host.
1. The store in `VirtoCommerce:Stores:DefaultStore`.
1. The only open store.

An operation that names another store in `store_id` runs with the values of that store.

| Value | Source |
| --- | --- |
| Currency and language | The default currency and language of the store. |
| Public origin, checkout and cart links | **Secure URL** of the store, then **URL**. |
| Anonymous shopping | The setting of the store that allows anonymous users. |
| Checkout links, addresses, and order list | [Store settings](#store-settings). |

![Read more](media/readmore.png){: width="20"} [Default store and domains](../../Configuration-Reference/appsettingsjson.md#stores)

## Store settings

The following settings are available in the settings of each store, in the **UCP** group:

| Setting | Default | Description |
| --- | --- | --- |
| `UCP.CheckoutLinkLifetimeMinutes` | `15` | How long a checkout link stays valid. |
| `UCP.CheckoutUrlTemplate` | Empty | The page that opens a checkout link, with `{token}` for the token of the link. If empty, `{store URL}/checkout?ucp_session={token}` is used. |
| `UCP.StoreManagedAddresses` | `false` | The Frontend assigns the addresses of the cart. Addresses sent by an agent are ignored. |
| `UCP.OrderListDefaultLimit` | `10` | The number of orders `list_orders` returns without a limit. UCP 3.1013.0 and higher. |
| `UCP.OrderListMaxLimit` | `50` | The largest number of orders on one `list_orders` page. UCP 3.1013.0 and higher. |
| `UCP.OrderListMaxScan` | `500` | The number of orders one `list_orders` call reads while it filters them by payment. UCP 3.1013.0 and higher. |

The module has no global settings in the back office.

## Application configuration

Configuration is read from the `UCP` section of the **appsettings.json** file:

{% include-markdown "../../Configuration-Reference/appsettingsjson.md" start="<!--ucp-start-->" end="<!--ucp-end-->" %}

## MCP scope settings

The MCP endpoint of UCP is the `ucp` scope of the MCP module. Its settings are in `MCP:Scopes:ucp`:

| Key | Use it to |
| --- | --- |
| `Enabled` | [Switch UCP off](#switch-ucp-off). |
| `PublicOrigin` | Set a fixed public origin if the Platform cannot see the public host, for example, behind a proxy that does not forward it. It replaces the store URL in the discovery profile and in the token audience. Checkout and cart links still use the store URL. |
| `Hosts` | [Serve the endpoint at `/mcp`](#serve-endpoint-at-mcp) of a host. |
| `AllowedOrigins` | List other sites whose web pages may call the endpoint. The own origin of the store is always allowed. |
| `AllowSelfRegisteredClients` | [Let agents register themselves](authenticated-buyer-setup.md#self-registered-agents). Off by default. |

The global `MCP:PublicOrigin` does not apply to this scope.

![Read more](media/readmore.png){: width="20"} [MCP configuration](../MCP/configuration.md#application-configuration)

### Serve endpoint at /mcp

With the [routes](quickstart.md#update-virto-cloud-environment) set up, the endpoint is available on the Frontend host at `/ucp/mcp`. No `Hosts` value is needed for this. To serve it also at a shorter address, `https://store.example.com/mcp`:

1. Add the host to `Hosts` and the new address to `Authorization:Resources`:

    ```json title="appsettings.json"
    "MCP": {
      "Scopes": {
        "ucp": {
          "Hosts": [ "store.example.com" ]
        }
      }
    },
    "Authorization": {
      "Resources": [
        "https://store.example.com/ucp/mcp",
        "https://store.example.com/mcp"
      ]
    }
    ```

1. Route `/mcp` from the Frontend host to the Platform.
1. Add the address to **Other resources** of the [OAuth application](authenticated-buyer-setup.md#register-oauth-client) of the agent.
1. Restart the Platform.

The two addresses are separate OAuth resources. A token issued for one is not accepted at the other. The discovery profile always names `/ucp/mcp`. A host can serve only one scope.

### Switch UCP off

To switch UCP off, set `Enabled` to `false` and restart every instance of the Platform:

```json title="appsettings.json"
"MCP": {
  "Scopes": {
    "ucp": { "Enabled": false }
  }
}
```

The Platform then answers `404` at `/ucp/*`, including the REST API, and at `/.well-known/ucp`.

To switch off single tools without a restart, use [Agent tools](/platform/user-guide/latest/mcp/connected-agents/#switch-tools-off) in the back office.

## OAuth-protected MCP resource

To let buyers sign in, list the address of the endpoint in `Authorization:Resources`. Add one address for each store host:

```yaml title="environments.yml"
Authorization__Resources__0: "https://store.example.com/ucp/mcp"
```

If `Resources` already lists other addresses, append this one rather than replacing the list. The setting is read at startup, so restart the Platform after changing it.

![Read more](media/readmore.png){: width="20"} [Authorization: Resources](../../Configuration-Reference/appsettingsjson.md#authorization)

![Read more](media/readmore.png){: width="20"} [Sign in buyers](authenticated-buyer-setup.md)

## Checkout links on several instances

Checkout links are stored in Redis if `ConnectionStrings:RedisConnectionString` is set. Without Redis, each instance keeps its own links in memory. A link opened on another instance is then reported as invalid or expired, and a restart loses all links. Use the same Redis for all instances of the Platform.

## Permissions

The module has no permissions of its own, and buyers need none:

| Action | What controls it |
| --- | --- |
| Anonymous shopping | The setting of the store that allows anonymous users. |
| Shopping as a signed-in buyer | The [sign-in of the buyer](authenticated-buyer-setup.md). xAPI checks that carts and orders belong to the buyer. |
| Viewing the audit log of tool calls | The `mcp:audit:read` permission. |
| Switching tools off, disconnecting agents of all buyers | The `mcp:manage` permission. |
| Changing the store settings of UCP | The permissions of the Store module. |

![Read more](media/readmore.png){: width="20"} [Manage connected agents](/platform/user-guide/latest/mcp/connected-agents/)

## Observability

The module reports its telemetry through the **OpenTelemetry** module 3.1002.0 and higher, or the **Application Insights** module 3.1007.0 and higher. Add the sources and meters of UCP and MCP to its configuration:

```json title="appsettings.json"
"OpenTelemetry": {
  "Enabled": true,
  "Endpoint": "http://collector:4317",
  "Sources": [ "VirtoCommerce.UCP", "VirtoCommerce.MCP", "Experimental.ModelContextProtocol" ],
  "Meters": [ "VirtoCommerce.UCP", "VirtoCommerce.MCP" ]
}
```

One trace then follows a REST or MCP request through the UCP operation, the xAPI call, and its SQL, search, and HTTP dependencies.

The meter exports the following counters:

| Metric | Description |
| --- | --- |
| `vc.ucp.operation.count` | UCP operations, by operation, transport, and outcome. |
| `vc.xapi.call.count` | xAPI GraphQL calls made for UCP operations. |
| `vc.xapi.failed_call.count` | xAPI GraphQL calls that failed. |
| `vc.xapi.canceled_call.count` | xAPI GraphQL calls that were canceled. |
| `vc.xapi.graphql.error.count` | GraphQL errors returned by xAPI. |
| `vc.xapi.mutation.call.count` | xAPI mutations. |
| `vc.xapi.mutation.failed_call.count` | xAPI mutations that failed. |
| `vc.dependency.call.count` | Calls of the module to its dependencies, such as the store of checkout links. |

`UCP:Observability:InputCaptureMode` defines when the input of an operation is written to logs and traces: `ErrorsOnly` (default), `Always`, or `None`. Only selected values are written, such as the search text, store, and product IDs. Tokens, buyer IDs, names, and street addresses are left out. Email addresses and phone numbers in the search text are masked, but the rest of the text is written as entered. To write no input, use `None`.


<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../quickstart">← Quickstart</a>
    <a href="../authenticated-buyer-setup">Signing in buyers →</a>
</div>

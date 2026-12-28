# MCP Configuration

To let agents connect, install the module, set the public origin, and open the endpoint for tokens.

## Set up MCP endpoint

1. Install `VirtoCommerce.MCP` and the modules that provide tools, such as Store or Catalog.
1. Set the public origin of the Platform and add the endpoint to `Authorization:Resources`:

    ```json title="appsettings.json"
    "MCP": {
      "PublicOrigin": "https://admin.example.com"
    },
    "Authorization": {
      "Resources": [ "https://admin.example.com/admin/mcp" ]
    }
    ```

    The address in `Resources` must match the address entered in the agents exactly, including the scheme and port.

1. If `Authorization:OAuthLoginPath` is set for the Frontend, [list the Platform host without a path](../Security/authentication/oauth-sign-in-and-consent.md#sign-in-page) in `Authorization:OAuthLoginPaths`.
1. Restart the Platform.
1. Grant users the permissions of their tools. Grant `mcp:approve` to other people than those who ask for changes.

Agents that do not register themselves also need an [OAuth application](/platform/user-guide/latest/security/oauth-applications/#register-ai-agent).

## Application configuration

{% include-markdown "../../Configuration-Reference/appsettingsjson.md" start="<!--mcp-start-->" end="<!--mcp-end-->" %}

## Self-registered agents

By default, an agent from any public site that publishes a client ID metadata document can ask to connect to `/admin/mcp` without an administrator, once the endpoint is listed in `Authorization:Resources`. The user still signs in and allows access, and the agent gets only the permissions of the user. To accept only the agents you trust, set `AllowedHosts`.

| What to change | Setting |
| --- | --- |
| Accept only registered agents in one scope. | `MCP:Scopes:{scope}:AllowSelfRegisteredClients`: `false`. |
| Accept agents of selected sites only. | `Authorization:ClientRegistration:ClientIdMetadataDocuments:AllowedHosts`, for example, `[ "claude.ai" ]`. |
| Turn metadata documents off for the whole Platform. | `Authorization:ClientRegistration:ClientIdMetadataDocuments:Enabled`: `false`. |
| Accept agents that use dynamic client registration. | `Authorization:ClientRegistration:DynamicRegistration:Enabled`: `true`. Off by default, because anyone can register a client. |

Without `AllowSelfRegisteredClients`, the default of the scope applies: on for `admin`, off for other scopes unless their module turns it on.

Closing a scope does not disconnect the agents already connected to it. Disconnect them in [Connected agents](https://docs.virtocommerce.org/platform/user-guide/mcp/connected-agents/#disconnect-agent).

![Read more](media/readmore.png){: width="20"} [Clients that register themselves](../Security/authentication/oauth-sign-in-and-consent.md#clients-that-register-themselves)

## Buyer scope

The `ucp` scope of the UCP module differs from other scopes:

* Its public origin is the URL of the store, not `MCP:PublicOrigin`. To set a fixed origin, use `MCP:Scopes:ucp:PublicOrigin`.
* If `MCP:Scopes:ucp:Enabled` is `false`, the REST API of UCP is switched off too.

![Read more](media/readmore.png){: width="20"} [UCP configuration](../UCP/configuration.md#mcp-scope-settings)

## Browser clients

The module checks the `Origin` header of requests sent by web pages. A page can call a scope only from the origin of the scope and from the origins in `AllowedOrigins`. Other origins get `403`. Requests without `Origin`, which server-side clients such as Claude and ChatGPT send, are not affected.

The module does not add CORS headers and does not limit the request rate. Configure both in the infrastructure in front of the Platform. A rate limit on `/*/mcp` is recommended, because an agent in a loop can call a tool hundreds of times a minute.

## Settings

The following settings are available in the back office:

| Setting | Default | Description |
| --- | --- | --- |
| `MCP.Approval.AllowSelfApproval` | `false` | Allows users to approve their own changes. |
| `MCP.Approval.PendingChangeLifetimeHours` | `72` | Lifetime of a pending change. |
| `MCP.Audit.Enabled` | `true` | Audits tool calls. |
| `MCP.Audit.LogArguments` | `true` | Stores the arguments of tool calls in the audit log. |
| `MCP.Cleanup.Enabled` | `true` | Runs the recurring cleanup job. |
| `MCP.Cleanup.Cron` | `0 3 * * *` | Cleanup schedule in UTC. |
| `MCP.Cleanup.AuditRetentionDays` | `90` | Retention of audit entries and finished jobs. |
| `MCP.Cleanup.PendingChangeRetentionDays` | `90` | Retention of applied, failed, rejected, and expired changes. |
| `MCP.Tools.Disabled` | Empty | Tools switched off, one per line: `tool`, `scope/tool`, or `scope/*`. The **Agent tools** screen writes this setting. |
| `MCP.Tools.MaxTake` | `50` | The largest number of rows a list tool returns per call. |

## Permissions

| Permission | Description |
| --- | --- |
| `mcp:approve` | Review, approve, and reject changes in the `admin` scope. Other scopes name their own approver permission. |
| `mcp:audit:read` | Read the audit log. |
| `mcp:manage` | Switch tools on and off. See and disconnect the agents of every user. |

There is no permission to connect an agent. Every tool checks the permission of the action it performs, the same one the back office and the REST API check.

## Observability

The module emits OpenTelemetry traces and metrics. To export them, add its source and meter to the [OpenTelemetry](../../Configuration-Reference/appsettingsjson.md#opentelemetry) configuration:

```json title="appsettings.json"
"OpenTelemetry": {
  "Enabled": true,
  "Endpoint": "http://collector:4317",
  "Sources": [ "VirtoCommerce.MCP", "Experimental.ModelContextProtocol" ],
  "Meters": [ "VirtoCommerce.MCP", "Experimental.ModelContextProtocol" ]
}
```

The trace ID of a call is stored in the audit log and returned to the agent with an error, so a user report leads to the trace.

## Troubleshooting

| Symptom | Cause |
| --- | --- |
| **This client application is not allowed to use the specified resource(s)** for a self-registered agent. | The scope does not allow self-registered agents, the endpoint is not in `Authorization:Resources`, or the MCP module is older than 3.1002.0. |
| **This client application is not allowed to use the specified scope**. | The OAuth application lacks the **profile** scope. |
| **The specified 'client_id' is invalid** for an agent without a client ID. | The metadata document cannot be used. The Platform log gives the reason. |
| `invalid_token` after the sign-in. | The token was issued for another address. Compare the URL in the agent with `Authorization:Resources` and the resources of the OAuth application. |
| `403` for a client that runs in a browser. | The origin of the page is not in `AllowedOrigins`. |
| Access tokens are refused, and the log has an error at startup. | `MCP:PublicOrigin` is not set outside the Development environment. |


<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../overview">← MCP module overview</a>
    <a href="../building-toolsets">Building toolsets →</a>
</div>

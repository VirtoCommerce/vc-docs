# Overview

The **MCP** module (`VirtoCommerce.MCP`) is the Platform infrastructure for the [Model Context Protocol](https://modelcontextprotocol.io). It hosts the MCP endpoints, signs users in with the OAuth server of the Platform, checks permissions, holds risky changes for approval, and audits every tool call. Feature modules register tools, prompts, and resources and keep only their business logic.

[![Source code](media/source_code.png)](https://github.com/VirtoCommerce/vc-module-mcp)

[![Latest release](media/latest_release.png)](https://github.com/VirtoCommerce/vc-module-mcp/releases)

For what administrators and approvers do in the back office, see the [user guide](https://docs.virtocommerce.org/platform/user-guide/mcp/overview/).

## Requirements

* Platform 3.1096.0 and higher for the first release of the module, 3.1000.0. Platform 3.1100.0 and MCP module 3.1002.0 and higher let agents connect with the endpoint URL only.
* The **Admin Shell** module, for the approval, audit log, tool switch, and connected agent screens.
* The **Background Jobs** module, for tools that start jobs. Without it, such a tool answers that background jobs are not available.

Each release of the module declares its own minimum Platform version in **module.manifest**. For example, MCP 3.1007.0 needs Platform 3.1113.0.

## Scopes

A scope is an MCP endpoint for one kind of agent. Only the tools, prompts, and resources marked for the scope are visible on it.

| Scope | Endpoint | Registered by | Who connects |
| --- | --- | --- | --- |
| `admin` | `/admin/mcp` | MCP module | Back-office users. Each user sees the tools their permissions allow. |
| `ucp` | `/ucp/mcp` | [UCP module](../UCP/overview.md) 3.1011.0 and higher | Buyers and shopping agents, anonymous or signed in. |
| Custom | `/{scope}/mcp` | Any module | Defined by the scope. |

A module can [register its own scope](building-toolsets.md#add-scope). The MCP module itself registers only `admin`. The `vendor` name is reserved for the vendor portal, but no released module serves `/vendor/mcp` yet.

Any scope can also be served at `/mcp` on its own host, set in `MCP:Scopes:{scope}:Hosts`. The two addresses are separate OAuth resources: a token issued for one is not accepted at the other.

Endpoints are stateless. The scope and the user are resolved for every request, so several Platform instances need no session affinity.

## Authentication

MCP endpoints accept only bearer tokens issued by the Platform for this endpoint, to an OAuth client, for a signed-in user. Cookies, API keys, basic authentication, and tokens of the client credentials grant are not accepted.

The `ucp` scope also serves anonymous requests. An anonymous request to a scope that requires a user gets `401` with a link to the protected resource metadata:

```http
GET /.well-known/oauth-protected-resource/{scope}/mcp
```

The metadata starts the OAuth flow in the MCP client: sign-in, [consent](../Security/authentication/oauth-sign-in-and-consent.md), and a token for the endpoint. On every request, the token is looked up in the token store, so a revoked token stops working at once.

An agent becomes an OAuth client in one of two ways:

* It [registers itself](../Security/authentication/oauth-sign-in-and-consent.md#clients-that-register-themselves). The Platform accepts its token only at its MCP endpoint.
* An administrator [registers it as an OAuth application](/platform/user-guide/latest/security/oauth-applications/#register-ai-agent).

!!! warning
    The Platform does not check the audience of a token issued to an agent that an administrator registered. The REST API and GraphQL accept such a token too, with the permissions of the user. Approval, confirmation, tool switches, and the MCP audit apply only to calls made through MCP. They protect against mistakes of the agent, not against someone who holds the token.

## Tool call flow

A `tools/call` request goes through the following steps:

1. The module resolves the scope and validates the token.
1. It checks the permissions of the scope and the tool, and whether the tool is switched off.
1. It validates the arguments. An unknown or missing argument is returned as an error of the tool, so the model can correct the call.
1. A tool with `[McpRequiresConfirmation]` asks the user in the chat, if the client supports it.
1. A tool with `[McpRequiresApproval]` runs only as a dry run, and the call is stored as a pending change with the preview. Otherwise, the tool runs as the user.
1. The call is audited with the user, OAuth client, arguments, outcome, duration, and trace ID.

When an approver approves a pending change, the module repeats the dry run as the requester and then runs the tool with the stored arguments as the approver.

## Built-in tools

These tools of the MCP module are available in the `admin` scope:

| Tool | Purpose |
| --- | --- |
| `list_pending_changes`, `get_pending_change` | View submitted changes. Approvers see all changes of the scope, other users only their own. |
| `approve_pending_change` | Approve a change and run it. Needs a confirmation in the chat, so clients that cannot ask are refused. |
| `reject_pending_change` | Reject a change. Requesters use it to withdraw their own changes. |
| `get_job_status`, `cancel_job` | Follow and cancel a background job started by a tool. |
| `search_settings`, `explain_setting` | Find and explain Platform settings. Need `platform:setting:read` and MCP 3.1004.0 and higher. Secrets are never returned. |

The four review tools are present in every scope that supports approval.

## REST API

The back-office screens use the API at `api/mcp`:

| Method and endpoint | Access | Description |
| --- | --- | --- |
| `GET /scopes` | Signed-in user. | Scopes, with whether the user approves changes in each. |
| `GET /summary` | Signed-in user. | Changes waiting for the user, failed calls of the last day, and switched-off tools. |
| `POST /pending-changes/search`<br>`GET /pending-changes/{id}` | Approver of the scope. | Submitted changes with their arguments, preview, and result. |
| `POST /pending-changes/{id}/approve`<br>`POST /pending-changes/{id}/reject` | Approver of the scope. | Review of a change. The optional body is `{ "comment": "..." }`. |
| `POST /audit/search` | `mcp:audit:read` | Search in the audit log. |
| `GET /tools`<br>`PUT /tools/availability` | `mcp:manage` | Tools of every scope and their switches. |
| `POST /connected-agents/search`<br>`DELETE /connected-agents/{id}` | The user of the agent, or `mcp:manage`. | Connected agents and their disconnection. |

The approve and reject endpoints refuse the token of an agent.


<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../../Background-Jobs/overview">← Background Jobs</a>
    <a href="../configuration">Configuration →</a>
</div>

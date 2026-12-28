# Overview

The **MCP** module connects AI agents, such as Claude, ChatGPT, or an agent of your own, to the back office through the [Model Context Protocol](https://modelcontextprotocol.io). You ask the agent in plain words, and it works with the Platform through the tools that the installed modules provide.

The agent works as the signed-in user:

* It sees only the tools the permissions of the user allow, in the stores and catalogs the user has access to.
* A change that needs approval waits until another person approves it in the back office.
* Every tool call is recorded in the audit log.

[![Source code](media/source_code.png)](https://github.com/VirtoCommerce/vc-module-mcp)

[![Latest release](media/latest_release.png)](https://github.com/VirtoCommerce/vc-module-mcp/releases)

## Requirements

The features described in this section are available with the following versions:

| Feature | Minimum versions |
| --- | --- |
| Connecting an agent with the MCP URL only. | Platform 3.1100.0, MCP module 3.1002.0. |
| The **Self-registered** mark of OAuth applications in Admin Shell. | Admin Shell 3.1097.0. |
| [Store admin toolset](store-admin-toolset.md). | Platform 3.1101.0, MCP module 3.1004.0, Store module 3.1015.0. |
| [Catalog toolset](catalog-toolset.md). | Platform 3.1109.0, MCP module 3.1006.0, Store module 3.1020.0, Catalog module 3.1058.0. |

The screens for approvals, the audit log, tool switches, and connected agents are part of [Admin Shell](../admin-shell/overview.md). The classic back office does not have them.

## Tools

On its own, the MCP module provides tools for reviewing changes, following background jobs, and explaining Platform settings. The tools for daily work come from other modules:

| Toolset | Module | Work |
| --- | --- | --- |
| [Store admin](store-admin-toolset.md) | Store | Create, check, configure, open, and close stores. |
| [Catalog](catalog-toolset.md) | Catalog | Set up catalogs, add and update products, and keep them on sale. |
| [Site Builder](../site-builder/ai-agents.md) | Site Builder | Edit pages, templates, and the theme of a store. |

All of them are served at the same address, **/admin/mcp**, so one connection gives the agent every toolset its user may use.

Two tools of the MCP module answer questions about settings: `search_settings` finds settings by keyword, module, or changed value, and `explain_setting` describes one of them. They need the `platform:setting:read` permission and MCP module 3.1004.0 and higher. They never change a setting and never show the value of a secret.

## Permissions

Connecting an agent needs no permission of its own. A tool checks the same permissions as the back office. The MCP module adds three permissions for the people who supervise agents:

| Permission | What the user can do |
| --- | --- |
| `mcp:approve` | Review, approve, and reject the changes agents submit. |
| `mcp:audit:read` | Read the log of tool calls. |
| `mcp:manage` | Switch tools on and off, and see and disconnect the agents of every user. |

Give `mcp:approve` to people other than those who ask agents for changes. By default, users cannot approve their own changes.

For installation and configuration, see [MCP module](https://docs.virtocommerce.org/platform/developer-guide/Fundamentals/MCP/overview/) in the developer guide.


<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../../contentful/overview">← Contentful module overview</a>
    <a href="../connect-an-agent">Connecting AI agent →</a>
</div>

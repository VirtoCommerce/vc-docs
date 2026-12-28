# Store Admin Toolset

With the store admin toolset, an AI agent creates, checks, and configures stores. For example, you can ask "Which stores are not ready to open?" or "Create a store for Germany with the same payment methods as the EU store".

## Prerequisites

Before using the toolset, make sure you have:

* Platform 3.1101.0 and higher.
* MCP module 3.1004.0 and higher.
* Store module 3.1015.0 and higher. Without the MCP module, the Store module works as before, and the tools are not available.
* An [agent connected](connect-an-agent.md) to the back office.

The other modules add their parts to the setup of a store:

| Part | Minimum version |
| --- | --- |
| Catalog of the store. | Catalog module 3.1054.0. |
| Payment methods. | Payment module 3.1013.0. |
| Shipping methods. | Shipping module 3.1012.0. |
| Tax provider. | Tax module 3.1012.0. |
| Filters on category and search pages. | Catalog module 3.1058.0. |
| Check for prices in the currencies of the store. | Pricing module 3.1014.0. |
| Check for the main fulfillment center. | Inventory module 3.1014.0. |

## Tools

The agent chooses the tools itself. You do not need to name them in your request.

| Tool | What it does | Needs approval |
| --- | --- | --- |
| `get_store_overview` | Shows how many stores are open, closed, or restricted, and what each one is missing. | No |
| `list_stores` | Lists the stores with their state, languages, currencies, catalog, and URL. | No |
| `get_store` | Shows the whole setup of one store. | No |
| `get_store_settings` | Shows the settings of a store with their meaning, default, and value. | No |
| `compare_store_settings` | Shows the settings that differ between two stores, or between a store and the defaults. | No |
| `get_store_readiness_report` | Lists what a store is missing before it opens and how to fix it. | No |
| `get_store_setup_options` | Shows what can be set up and which catalogs, methods, and providers can be chosen. | No |
| `create_configured_store` | Creates a store with its whole setup in one call. The store is created closed. | Yes |
| `apply_store_setup` | Changes one or several parts of the setup. | Yes |
| `open_store` | Opens a store. The call is refused while something blocks the store from opening. | Yes |
| `close_store` | Closes a store. | Yes |

## How changes are applied

Every change waits in [Agent approvals](agent-approvals.md). Before submitting it, the agent can make a dry run, which shows the same preview and changes nothing.

Keep in mind that:

* A list, such as languages or payment methods, is the complete new list. A value added to the store while the change waits is removed when the change is approved.
* If one part of a setup fails, the parts applied before it stay applied. The answer names them. Repeat the same request to finish the setup.
* The agent never shows secrets, such as payment keys. Enter them in the back office yourself.

## Launch new store with agent

You can copy this request and adapt it:

```text
Launch a new store with the Virto Commerce store admin tools.
1. Ask me for the name of the store, its catalog, languages, currencies, payment methods,
   shipping methods, and tax provider. Offer only what the setup options list.
2. Make a dry run. Show me the changes and what the store would still miss.
3. When I confirm, submit the change. Tell me that it waits in Agent approvals.
4. After the approval, read the readiness report. Fix what you can, with a dry run first.
   For the rest, give me the links to the back office.
5. When nothing blocks the opening, make a dry run of opening the store and submit it when I confirm.
Never ask me for a secret, such as a payment key.
```

## Permissions

Grant these permissions to a store administrator who works through an agent:

| Permission | Purpose |
| --- | --- |
| `store:read` | View stores. Can be limited to selected stores. |
| `store:create` | Create stores. Cannot be limited to selected stores. |
| `store:update` | Change, open, and close stores. Can be limited to selected stores. |
| `catalog:read`, `catalog:create`, `catalog:update` | View and choose a catalog, create a new one, and change it. |
| `catalog:BrowseFilters:Read`, `catalog:BrowseFilters:Update` | View and change the filters of the store. |
| `payment:read`, `payment:update` | View and change payment methods, with Payment module 3.1016.0 and higher. |
| `shipping:read`, `shipping:update` | View and change shipping methods. |
| `tax:read`, `tax:update` | View and change the tax provider. |
| `pricing:read`, `inventory:fulfillment:read` | See what is missing in prices and fulfillment centers. |
| `platform:setting:read` | Ask about the settings of the Platform. |
| `store:access`, `mcp:audit:read` | Open the **Stores** screen and **Agent audit log**. |

`pricing:read` and the two `catalog:BrowseFilters` permissions work only when granted without limits to selected objects.

The approver needs `mcp:approve` and the same permissions, because an approved change runs under the account of the approver.


<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../connected-agents">← Managing connected agents</a>
    <a href="../catalog-toolset">Catalog toolset →</a>
</div>

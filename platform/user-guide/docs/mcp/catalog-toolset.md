# Catalog Toolset

With the catalog toolset, an AI agent sets up catalogs, adds and updates products with prices, stock, and images, and finds out why customers cannot buy a product. For example, you can ask "Which products of the EU store are not for sale, and why?" or "Add these 200 printers from my list".

## Prerequisites

Before using the toolset, make sure you have:

* Platform 3.1109.0 and higher.
* MCP module 3.1006.0 and higher.
* Store module 3.1020.0 and higher.
* Catalog module 3.1058.0 and higher. Without the MCP module, the Catalog module works as before, and the tools are not available.
* Pricing module 3.1014.0 and higher, to read and save prices.
* Inventory module 3.1014.0 and higher, to read and save stock and to manage fulfillment centers.
* An [agent connected](connect-an-agent.md) to the back office.

## Tools

The toolset has tools that only read data and tools that change it.

### Read data

These tools change nothing and need no approval:

| Tool | What it does |
| --- | --- |
| `get_catalog_overview` | Shows the stores with their catalogs and the number of listed and hidden products. |
| `get_catalog_structure` | Shows the category tree of a catalog and the properties of the categories. |
| `get_virtual_catalog` | Shows the categories of a virtual catalog with the categories and products linked to them. |
| `search_products` | Finds products of a store by keyword or category and shows whether customers can buy them. |
| `get_product` | Shows one product with its prices, stock, and the reasons why it cannot be bought. |
| `find_products_not_for_sale` | Finds the products customers cannot buy and explains why. Checks up to 100 SKUs or one page of store products per call. |
| `list_fulfillment_centers` | Lists the fulfillment centers with the stores that use them. Part of the Inventory module. |

### Change data

Every tool except `upload_product_image` needs approval:

| Tool | What it does |
| --- | --- |
| `setup_catalog` | Adds the category tree and properties to a physical catalog. Existing categories and properties stay as they are. |
| `apply_catalog_changes` | Adds, renames, moves, and removes categories. Adds, changes, and removes properties. |
| `create_virtual_catalog` | Creates a virtual catalog with links to categories and products of physical catalogs. |
| `apply_virtual_catalog_changes` | Changes the categories and links of a virtual catalog. |
| `save_products` | Adds and updates products by SKU, up to 5,000 per call. |
| `upload_product_image` | Uploads one image for a SKU: JPEG, PNG, GIF, or WebP, up to 10 MB. It does not change the product, so it needs no approval. |
| `take_products_off_sale` | Hides products or keeps them visible but not available for purchase. Deletes nothing. |
| `put_products_on_sale` | Makes products active and available for purchase. Refuses a product that something else keeps from being bought and gives the reasons. |
| `delete_products` | Deletes products by SKU with their variations, prices, and stock. This cannot be undone. |
| `set_up_fulfillment_center` | Creates or changes a fulfillment center and can link it to a store. Part of the Inventory module. |

!!! note
    The toolset does not create physical catalogs. A new store gets its catalog in the [store setup](store-admin-toolset.md).

## How changes are applied

Every change waits in [Agent approvals](agent-approvals.md). A dry run shows the same preview and refuses what the real call would refuse.

After the approval, saving, deleting, and taking products off or putting them on sale run as background jobs. The **Background Jobs** module is required for them. Ask the agent for the status of the job: the result names every product that was refused.

Keep in mind that:

* Customers see a change after the search index is updated.
* If the store has no price list for a currency, the toolset creates one and assigns it to this store only.
* A catalog can be shared by several stores. The preview says which stores a change to the catalog affects.

## Add products with agent

You can copy this request and adapt it:

```text
Add products to a store with the Virto Commerce catalog tools.
1. Read the catalog overview and ask me which store. Read the structure of its catalog.
2. Map each product I give you to SKU, name, category, properties, description, images,
   price, and stock. Ask me about anything that does not map. Never invent a value.
3. Upload the images first.
4. Make a dry run. Show me the summary and every refused product with its reason.
5. When I confirm, submit the change. Tell me that it waits in Agent approvals.
   After the approval, follow the job and show me the result.
6. When the products are in the search index, check which of them customers still cannot buy.
```

## Permissions

Grant these permissions to a catalog manager who works through an agent:

| Permission | Purpose |
| --- | --- |
| `catalog:read`, `store:read` | View catalogs and products. |
| `catalog:update` | Change catalogs and products. |
| `catalog:create` | Create virtual catalogs. |
| `catalog:delete` | Delete products. |
| `catalog:categories:create`, `catalog:products:create` | Add categories and products. |
| `catalog:categories:link`, `catalog:products:link` | Link categories and products to a virtual catalog. |
| `catalog:metadata-property:edit`, `catalog:dictionary-property:edit` | Change properties and their dictionary values. |
| `platform:asset:create` | Upload images. |
| `pricing:read`, `pricing:create`, `pricing:update` | View and save prices, and create a price list when the store has none. |
| `inventory:read`, `inventory:update` | View and save stock. |
| `inventory:fulfillment:read`, `inventory:fulfillment:edit` | View and set up fulfillment centers. To link a center to a store, the user also needs `store:update`. |
| `catalog:access`, `pricing:access`, `inventory:access`, `mcp:audit:read` | Open the back-office screens the answers link to and **Agent audit log**. |

You can limit the catalog permissions to selected catalogs and `store:read` to selected stores. `catalog:create`, the two property permissions, and the pricing permissions work only when granted without such limits.

The approver needs `mcp:approve` and the same permissions. An approved change does only what both the requester and the approver may do.


<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../store-admin-toolset">← Store admin toolset</a>
    <a href="../../ai-doc-processing/overview">AI Smart Capture module overview →</a>
</div>

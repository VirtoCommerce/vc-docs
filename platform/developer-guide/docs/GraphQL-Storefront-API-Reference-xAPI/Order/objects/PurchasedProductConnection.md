# PurchasedProductConnection ==~object~==

This type represents a connection of purchased products.

## Fields

| Field                                                                                                                       | Description                                                          |
|-----------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------|
| `totalCount` ==Int==                                                                                                        | The total number of products, regardless of pagination.              |
| `pageInfo` [==PageInfo!==](/platform/developer-guide/latest/GraphQL-Storefront-API-Reference-xAPI/Catalog/objects/PageInfo) | Information about the current page and navigation in the connection. |
| `edges` ==[PurchasedProductEdge]==                                                                                          | An array of edges with products and their cursors.                   |
| `items` [==[PurchasedProduct]==](PurchasedProduct.md)                                                                       | An array of products on the current page.                            |
| `quickFilters` [==[PurchasedProductQuickFilter!]!==](PurchasedProductQuickFilter.md)                                        | Quick filters with the number of products each of them returns.      |

<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../facet-range-type">← FacetRangeType</a>
    <a href="../PurchasedProduct">PurchasedProduct →</a>
</div>

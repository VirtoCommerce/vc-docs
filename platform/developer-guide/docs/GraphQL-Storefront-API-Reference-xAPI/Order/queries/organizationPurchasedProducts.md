# organizationPurchasedProducts ==~query~==

This query returns the products ordered by all members of an organization, one item per product. The user must be signed in and belong to this organization. In all other respects, the query works like [purchasedProducts](purchasedProducts.md).

!!! note
    This query is available in the xOrder module, version 3.1022.0 or higher.

## Arguments

| Argument                    | Description                                                                                                                                         |
|-----------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------|
| `storeId` ==String!==       | The Id of the store. Current prices and stock are taken from this store.                                                                            |
| `currencyCode` ==String==   | The currency of the current prices, for example `USD`. If empty, the default currency of the store is used.                                         |
| `cultureName` ==String==    | The language to retrieve data in, for example `en-US`.                                                                                              |
| `organizationId` ==String== | The Id of the organization. Always pass it: without it, the request is rejected.                                                                    |
| `keyword` ==String==        | Words to find in the product name, SKU, or brand. A product must match all of them.                                                                 |
| `sort` ==String==           | The sorting order: `lastOrderedDate`, `quantity`, `ordersCount`, `name`, or `price`, with `:asc` or `:desc`. The default is `lastOrderedDate:desc`. |
| `quickFilter` ==String==    | Returns only a group of products: `all`, `reorderDue`, `priceChanged`, or `lowStock`.                                                               |
| `productIds` ==[String!]==  | Returns only these products, for example to read the order history of one product.                                                                  |
| `after` ==String==          | A cursor value to paginate through the results.                                                                                                     |
| `first` ==Int==             | The number of products to return. The maximum is 100.                                                                                               |

## Possible returns

| Possible return                                                          | Description                         |
|--------------------------------------------------------------------------|-------------------------------------|
| [`PurchasedProductConnection`](../objects/PurchasedProductConnection.md) | A connection of purchased products. |

## Example

<div class="grid" markdown>

```graphql title="Query"
{
  organizationPurchasedProducts(
    storeId: "B2B-store"
    organizationId: "testidorg"
    quickFilter: "lowStock"
    first: 10
  ) {
    totalCount
    items {
      productId
      name
      ordersCount
      quantity
      availableQuantity
    }
  }
}
```

```json title="Return"
{
  "data": {
    "organizationPurchasedProducts": {
      "totalCount": 1,
      "items": [
        {
          "productId": "product_id_2",
          "name": "Caramel Syrup, 1 L",
          "ordersCount": 2,
          "quantity": 10,
          "availableQuantity": 6
        }
      ]
    }
  }
}
```

</div>

<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../purchasedProducts">← PurchasedProducts query</a>
    <a href="../../objects/customer-order-type">CustomerOrderType →</a>
</div>

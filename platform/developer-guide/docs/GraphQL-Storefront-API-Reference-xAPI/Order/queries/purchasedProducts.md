# purchasedProducts ==~query~==

This query returns the products that the current user has ordered, one item per product, with totals across all orders, current price, and stock. The user must be signed in. Cancelled orders and lines are not counted in the totals.

!!! note
    This query is available in the xOrder module, version 3.1022.0 or higher.

## Arguments

| Argument                   | Description                                                                                                                                         |
|----------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------|
| `storeId` ==String!==      | The Id of the store. Current prices and stock are taken from this store.                                                                            |
| `currencyCode` ==String==  | The currency of the current prices, for example `USD`. If empty, the default currency of the store is used.                                         |
| `cultureName` ==String==   | The language to retrieve data in, for example `en-US`.                                                                                              |
| `keyword` ==String==       | Words to find in the product name, SKU, or brand. A product must match all of them.                                                                 |
| `sort` ==String==          | The sorting order: `lastOrderedDate`, `quantity`, `ordersCount`, `name`, or `price`, with `:asc` or `:desc`. The default is `lastOrderedDate:desc`. |
| `quickFilter` ==String==   | Returns only a group of products: `all`, `reorderDue`, `priceChanged`, or `lowStock`.                                                               |
| `productIds` ==[String!]== | Returns only these products, for example to read the order history of one product.                                                                  |
| `after` ==String==         | A cursor value to paginate through the results.                                                                                                     |
| `first` ==Int==            | The number of products to return. The maximum is 100.                                                                                               |

## Possible returns

| Possible return                                                          | Description                         |
|--------------------------------------------------------------------------|-------------------------------------|
| [`PurchasedProductConnection`](../objects/PurchasedProductConnection.md) | A connection of purchased products. |

## Example

<div class="grid" markdown>

```graphql title="Query"
{
  purchasedProducts(
    storeId: "B2B-store"
    currencyCode: "USD"
    cultureName: "en-US"
    keyword: "cups"
    sort: "lastOrderedDate:desc"
    first: 10
  ) {
    totalCount
    quickFilters {
      name
      count
    }
    items {
      productId
      name
      sku
      ordersCount
      quantity
      lastOrderedDate
      lastQuantity
      lastPlacedPrice {
        amount
      }
      availableQuantity
      isReorderDue
      isPriceChanged
      isLowStock
      orders {
        orderNumber
        orderDate
        quantity
      }
    }
  }
}
```

```json title="Return"
{
  "data": {
    "purchasedProducts": {
      "totalCount": 1,
      "quickFilters": [
        { "name": "all", "count": 1 },
        { "name": "reorderDue", "count": 0 },
        { "name": "priceChanged", "count": 1 },
        { "name": "lowStock", "count": 0 }
      ],
      "items": [
        {
          "productId": "product_id_1",
          "name": "Paper Coffee Cups, 12 oz, 50 pack",
          "sku": "CP-2012",
          "ordersCount": 2,
          "quantity": 18,
          "lastOrderedDate": "2026-12-10T10:15:30Z",
          "lastQuantity": 10,
          "lastPlacedPrice": {
            "amount": 10.8
          },
          "availableQuantity": 240,
          "isReorderDue": false,
          "isPriceChanged": true,
          "isLowStock": false,
          "orders": [
            {
              "orderNumber": "CO261210-00001",
              "orderDate": "2026-12-10T10:15:30Z",
              "quantity": 10
            },
            {
              "orderNumber": "CO261112-00004",
              "orderDate": "2026-11-12T09:02:11Z",
              "quantity": 8
            }
          ]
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
    <a href="../orderLineItemStatuses">← OrderLineItemStatuses query</a>
    <a href="../organizationPurchasedProducts">OrganizationPurchasedProducts query →</a>
</div>

# productsPricesSum ==~query~==

This query calculates the prices of several products with quantities, and their total, without creating a cart. If a product is listed more than once, its quantities are added up.

Products that cannot be priced are left out of the total and reported in `validationErrors`. This includes configurable products, because their price depends on the selected options.

!!! note
    This query is available in the xCart module, version 3.1055.0 or higher.

## Arguments

| Argument                                                                         | Description                                                                                                            |
|----------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------|
| `storeId` ==String!==                                                            | The Id of the store.                                                                                                   |
| `currencyCode` ==String!==                                                       | The currency of the prices, for example `USD`.                                                                         |
| `cultureName` ==String==                                                         | The language to retrieve data in, for example `en-US`.                                                                 |
| `items` [ ==[InputPricesSumItemType!]!== ](../objects/InputPricesSumItemType.md) | The products and their quantities. The `XCart.Limits.MaxItemsPerRequest` setting limits their number, 1000 by default. |

## Possible returns

| Possible return                                                | Description                               |
|----------------------------------------------------------------|-------------------------------------------|
| [`ProductsPricesSumType`](../objects/ProductsPricesSumType.md) | The total and the prices of each product. |

## Example

<div class="grid" markdown>

```graphql title="Query"
{
  productsPricesSum(
    storeId: "B2B-store"
    currencyCode: "USD"
    cultureName: "en-US"
    items: [
      { productId: "product_id_1", quantity: 10 }
      { productId: "product_id_2", quantity: 4 }
    ]
  ) {
    total {
      amount
    }
    discountTotal {
      amount
    }
    items {
      productId
      quantity
      placedPrice {
        amount
      }
      extendedPrice {
        amount
      }
    }
    validationErrors {
      objectId
      errorCode
      errorMessage
    }
  }
}
```

```json title="Return"
{
  "data": {
    "productsPricesSum": {
      "total": {
        "amount": 142.8
      },
      "discountTotal": {
        "amount": 0
      },
      "items": [
        {
          "productId": "product_id_1",
          "quantity": 10,
          "placedPrice": {
            "amount": 11.4
          },
          "extendedPrice": {
            "amount": 114
          }
        },
        {
          "productId": "product_id_2",
          "quantity": 4,
          "placedPrice": {
            "amount": 7.2
          },
          "extendedPrice": {
            "amount": 28.8
          }
        }
      ],
      "validationErrors": []
    }
  }
}
```

</div>

<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../getSavedForLater">← GetSavedForLater query</a>
    <a href="../../objects/cart-type">CartType →</a>
</div>

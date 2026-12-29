# PricesSumItemType ==~object~==

This type represents the prices of one product in the result of the [productsPricesSum](../queries/productsPricesSum.md) query.

## Fields

| Field                                             | Description                                                 |
|---------------------------------------------------|-------------------------------------------------------------|
| `productId` ==String!==                           | The Id of the product.                                      |
| `quantity` ==Int!==                               | The quantity of the product.                                |
| `listPrice` [ ==MoneyType!== ](money-type.md)     | The list price of one unit for this quantity.               |
| `salePrice` [ ==MoneyType!== ](money-type.md)     | The sale price of one unit for this quantity.               |
| `placedPrice` [ ==MoneyType!== ](money-type.md)   | The price of one unit after discounts.                      |
| `extendedPrice` [ ==MoneyType!== ](money-type.md) | The total for this quantity after discounts.                |
| `listTotal` [ ==MoneyType!== ](money-type.md)     | The total for this quantity at the list price.              |
| `showPlacedPrice` ==Boolean!==                    | Indicates whether to show the placed price to the customer. |

<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../ProductsPricesSumType">← ProductsPricesSumType</a>
    <a href="../InputPricesSumItemType">InputPricesSumItemType →</a>
</div>

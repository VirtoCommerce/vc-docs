# PurchasedProductOrder ==~object~==

This type represents an order line with a purchased product.

## Fields

| Field                                                                                                                                   | Description                                                                                                           |
|-----------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------|
| `orderId` ==String!==                                                                                                                   | The Id of the order.                                                                                                  |
| `orderNumber` ==String!==                                                                                                               | The order number.                                                                                                     |
| `orderDate` ==DateTime!==                                                                                                               | The date the order was placed.                                                                                        |
| `orderStatus` ==String==                                                                                                                | The order status.                                                                                                     |
| `orderStatusDisplayValue` ==String==                                                                                                    | The localized order status.                                                                                           |
| `isCancelled` ==Boolean!==                                                                                                              | Indicates whether the order or this line was cancelled. Cancelled lines are not counted in the totals of the product. |
| `quantity` ==Int!==                                                                                                                     | The number of units ordered.                                                                                          |
| `showPlacedPrice` ==Boolean!==                                                                                                          | Indicates whether to show the placed price to the customer.                                                           |
| `placedPrice` [ ==MoneyType!== ](/platform/developer-guide/latest/GraphQL-Storefront-API-Reference-xAPI/Cart/objects/money-type)        | The unit price paid, after the line discount.                                                                         |
| `placedPriceWithTax` [ ==MoneyType!== ](/platform/developer-guide/latest/GraphQL-Storefront-API-Reference-xAPI/Cart/objects/money-type) | The unit price with tax paid, after the line discount.                                                                |

<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../PurchasedProduct">← PurchasedProduct</a>
    <a href="../PurchasedProductQuickFilter">PurchasedProductQuickFilter →</a>
</div>

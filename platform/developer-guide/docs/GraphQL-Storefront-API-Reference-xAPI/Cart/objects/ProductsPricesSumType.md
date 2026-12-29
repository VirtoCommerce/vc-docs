# ProductsPricesSumType ==~object~==

This type represents the total of several products and the prices of each of them.

## Fields

| Field                                                                        | Description                                               |
|------------------------------------------------------------------------------|-----------------------------------------------------------|
| `total` [ ==MoneyType!== ](money-type.md)                                    | The total price of the products.                          |
| `discountTotal` [ ==MoneyType!== ](money-type.md)                            | The total discount.                                       |
| `items` [ ==[PricesSumItemType!]!== ](PricesSumItemType.md)                  | The prices of each product.                               |
| `validationErrors` [ ==[ValidationErrorType!]!== ](validation-error-type.md) | Products that are left out of the total, with the reason. |

<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../InputUpdateCartQuantityItem">← InputUpdateCartQuantityItem</a>
    <a href="../PricesSumItemType">PricesSumItemType →</a>
</div>

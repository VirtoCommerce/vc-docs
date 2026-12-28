# Which Location Fulfills Order

When several locations hold the same product, Virto Commerce takes the ordered quantity from the store's default fulfillment center first. The rest comes from the other fulfillment centers assigned to the store.

## How stock is taken

Stock is taken in the following order:

1. The default fulfillment center is used first.
1. If it does not have enough stock, the rest comes from the available fulfillment center with the most stock, then from the next one.
1. Virto Commerce saves how much came from each fulfillment center.

For example, a buyer orders 10 units. Three fulfillment centers have the product:

| Fulfillment center | In stock | Taken for the order |
| --- | --- | --- |
| Chicago (default) | 6 | 6 |
| Atlanta | 9 | 4 |
| Dallas | 3 | 0 |

## When stock is returned

The quantity goes back to the fulfillment centers it came from when:

* The order is cancelled or deleted.
* A line item is removed from the order.

## Set up

To take stock from several fulfillment centers, check the following settings:

* **Store**: Select the **Default fulfillment center** and the **Available fulfillment centers**.
* **Product**: Keep **Track inventory** on. It is on by default for physical products.
* **Order settings**: Keep **Adjust inventory for orders** on. It is on by default.

!!! note
    * Stock is taken in this order even if the buyer picks up the order at another location.
    * Changing the quantity in an existing line item does not change the stock. Adding or removing a line item does.
    * The warehouse that ships the order is selected in your ERP or warehouse management system.

![Readmore](media/readmore.png){: width="25"} [Manage product availability](../catalog/setting-product-availability.md)

![Readmore](media/readmore.png){: width="25"} [Ship one order from several warehouses](../order-management/shipping-from-several-warehouses.md)


<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../managing-fulfillment-centers">← Managing fulfillment centers</a>
    <a href="../settings">Inventory module settings →</a>
</div>

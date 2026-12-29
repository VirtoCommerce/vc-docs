# Orders

The **Orders** page shows what you have ordered and lets you order it again. It has two views:

* **Orders**: One row per order. Use it to [find an order](#find-orders), check its status, and [order its products again](#reorder-from-order).
* **Items**: One row per product you have ordered, across all your orders. Use it to [reorder individual products](#items-view).

To change the view, click **Orders** or **Items** next to the search field. The page opens in the view you used last in this browser.

![Orders view](../media/orders-view.png){: style="display: block; margin: 0 auto;" }

!!! note
    The views, search by product, and the reorder window appear in Frontend version 2.66.0 and higher. They require the xOrder module, version 3.1022.0 or higher, and the xCart module, version 3.1055.0 or higher.

## View orders of your company

If you are allowed to view the orders of your organization, the account menu has two items under **Orders**:

* **All orders**: Orders placed by everyone in your organization. Each row shows who placed the order.
* **My orders**: Only your own orders. This is the default.

![All orders and My orders in the account menu](../media/orders-account-menu.png){: style="display: block; margin: 0 auto;" }

Your choice applies to both views and is remembered in this browser. In the **Orders** view, changing it clears the search and the filters. On a mobile device, the items are in the mobile menu under **Orders** while the **Orders** page is open.

## Find orders

In the **Orders** view, you can:

* Search by product name, SKU, or order number: enter the text and press **Enter**. If products match, each row shows the matching product first, with the matching words highlighted.
* Filter by status: click one or more statuses above the list. The number next to a status shows how many orders have it.
* Filter by date: click **Filters**, select the dates, and click **Apply**. If **All orders** is selected, you can also filter by buyer name.
* Sort by order number, date, or total: click the column name. On smaller screens, select the sort order above the list.

To remove the filters, click **Reset filters**. On smaller screens, click **Filters**, and then **Reset**.

![Orders with matching products](../media/orders-search.png){: style="display: block; margin: 0 auto;" }

If nothing you ordered matches the search, the page offers to look for the product in the catalog.

## View order details

To see the products of an order without leaving the list, click the arrow at the end of its row. To open the order, click its number:

![Order details](../media/order-details.png)

Here you can:

* View the list of the ordered items grouped by vendor.
* View order totals and subtotals, including prices per item, shipping costs, and taxes.
* View shipping and billing details.

    !!! note
        Shipping method and shipping address appear only for physical products.

* Print your order information.
* Pay for the order if its status is **New** or **Payment required**: click **Pay now**.
* Add all items to the cart again, if the order is completed: click **Reorder all**.

## Reorder from order

To order products from a previous order again:

1. In the **Orders** view, click **Reorder** in the order's row. A window opens with the products of the order. All available products are selected.
1. Clear the products you do not need, and change the quantities.

    ![Reorder window](../media/orders-reorder-window.png){: style="display: block; margin: 0 auto;" }

1. Click **Add items to cart**. The button shows the number of selected items.

The window shows current prices and stock. If a price has changed since the order, the product has a **Price up** or **Price down** label with the previous price.

Products that you cannot add are listed separately:

* A product that is out of stock or no longer available cannot be reordered.
* For a [configurable product](../shopping/configurable-products.md), choose the options on its page again.

If there is less in stock than you ordered, the Frontend adds what is available and tells you which products were affected.

## Items view

The **Items** view lists every product you have ordered, with the number of orders, the total quantity, the date of the last order, and the current price:

![Items view](../media/orders-items-view.png){: style="display: block; margin: 0 auto;" }

Cancelled orders are not counted.

### Find items

To find a product, search by name, SKU, or brand, or click one of the filters above the list:

| Filter | Products it shows |
| --- | --- |
| **All items** | Everything you have ordered. |
| **Reorder due** | Products you usually order again by now. The Frontend compares the time since your last order with your average time between orders, so the product must have been ordered on at least two different days. |
| **Price changed** | Products with a different list price than at your last order. Discounts are not taken into account. |
| **Low stock** | Products with little stock left, or none. The store sets the limit. |

To sort the list, click a column name. On smaller screens, select the sort order above the list.

### Reorder items

To reorder one product, click **Reorder** in its row. The Frontend adds the quantity from your last order to the cart. The row then shows the quantity in the cart, and you can change it there. For a configurable product, click **Choose options** to open its page.

To reorder several products at once:

1. Select the products. A bar with the number of items and the total appears at the bottom.
1. Click **Add items to cart** in the bar.

![Several items selected](../media/orders-items-selection.png){: style="display: block; margin: 0 auto;" }

You cannot select configurable products and products that are out of stock, no longer available, or already in the cart.

### View order history of item

To see when and at what price you ordered a product, click the arrow at the end of its row. To open these orders in the **Orders** view, click the link below them, for example **Show these 3 orders**:

![Orders with this item](../media/orders-items-history.png){: style="display: block; margin: 0 auto;" }

## Return request

Once your order reaches the **Completed** status, you can [request a return](returns.md).


<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../dashboard">← Dashboard</a>
    <a href="../returns">Returns →</a>
</div>
# Order Information

Once the order is created by the customer, the details are immediately displayed in the Virto Commerce Platform.

To view the list of orders:

1. Click **Orders** in the main menu.
1. The next blade displays the list of customer orders, which can be filtered by the date ranges.

    ![Filters](media/time-range-filter.png)

    Click the three dots to the left of any order or right-click to open a dropdown menu and:

    - Start managing the order.
    - Copy order id or number.
    - Apply quick filters.
    - Delete the order.

    ![Quick filters](media/quick-filters.png) 

1. Select an order from the list to view its details. 

## General order information

![General order information](media/order-fields-1.png)

## Shipment, payment, AvaTax information

![Other order information](media/other-order-information.png)

## Work across stores

One back office serves all your stores:

* **See the store**: The order list shows the store of each order.
* **Filter orders**: Filter the list by store, organization or customer, and save the filters you use often. Quick filters in the order menu need [order indexing](indexation.md).
* **Limit access**: [Limit order permissions to selected stores](../security/order-manager.md#limit-permission-scope).
* **Report per store**: Build a report for each store with the [SQL Queries module](../sql-queries/overview.md) or [Power BI Reports](../integrations/power-bi/overview.md).

## Orders in Admin Shell

Starting with Orders module 3.1022.0, the order screens in [Admin Shell](../admin-shell/overview.md) show the time of each order, filter the order list from its search bar, and open for read-only roles without errors. The search bar filters need Admin Shell 3.1099.0 or higher.

### Order creation time

The **Created** field shows the date and time, for example **Nov 19, 2026, 12:18 AM**, in the order, payment, capture, refund, and shipment blades. In the order list, the customer's orders, and the operations list, the **Created** column shows the date with the time under it. Orders placed on the same day are easy to tell apart.

Date and time follow the regional format and time zone set in Admin Shell. Without these settings, the browser's format and time zone are used.

![Order creation time](media/admin-shell-order-created-time.png){: style="display: block; margin: 0 auto;" }

!!! note
    Quotes, returns, and subscriptions still show the date only.

### Filter order list

To filter the order list:

1. Click **Orders** in the main menu.
1. Click the filter icon next to the search bar.
1. Select one or more filters. The list updates at once:
    * **Status**: one or more order statuses.
    * **Created**: a period in whole days, in your time zone.
    * **Store**: one or more stores. This filter is available only with the **store:read** permission.

    ![Order list filters](media/admin-shell-order-list-filters.png){: style="display: block; margin: 0 auto;" }

1. Optionally, click **Save as view** to save the filters as your own view.

Active filters appear as chips next to the search bar. They are kept in the blade address, so a copied link opens the list with the same filters. Click **✕** on a chip to remove a filter, or **Clear filters** to remove all of them.

The views dropdown next to the list title offers built-in views: **New orders**, **Today**, **Last 7 days**, and **Last 30 days**, plus the views you save.

!!! note
    The **Select filter** dropdown and the **Include prototypes** toggle of the earlier order list are removed. Filters saved there are not carried over. Re-create them as views.

### Read-only access

A role with only the **order:access** and **order:read** permissions opens orders without errors. Without the **store:read** permission, the order shows its store as text instead of a store dropdown. Dynamic properties are counted only with the **platform:dynamic_properties:read** permission.

![Order opened by a read-only role](media/admin-shell-order-read-only.png){: style="display: block; margin: 0 auto;" }

<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../overview">← Order module overview</a>
    <a href="../managing-documents">Managing documents →</a>
</div>

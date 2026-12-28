# Search and Filter Lists

Many lists in Admin Shell have a search bar that combines search, filters, and saved views in one row. It works the same way in every module. The filters themselves differ: each list offers the ones its data needs.

The search bar described here is available with Admin Shell 3.1101.0 and higher. The module that owns the list must also support it. For example:

| List | Module version | Filters | Built-in view |
| --- | --- | --- | --- |
| **Quotes** | Quote 3.1009.0 | **Status**, **Store**, **Created** | **Waiting for a proposal** |
| **Returns** | Return 3.1008.0 | **Status**, **Store**, **Create date**, **Submitted only** | **Awaiting review** |
| **Contracts** | Contracts 3.1010.0 | **Status**, **Store**, **Active now**, **Within period** | |
| **Loyalty Programs** | Loyalty 3.1013.0 | **Stores**, **Active only** | |
| **Loyalty Missions** | Loyalty 3.1013.0 | **Stores**, **Active only**, **Status** | |
| **Ratings & Reviews** | Customer Reviews 3.1012.0 | **Status** | **To moderate** |
| **Webhooks** | Webhooks 3.1007.0 | **Event**, **Active** | |
| **Audit records** | Audit Log 3.1006.0 | **Operation type**, **Date** | |

For the order list, see [Filter order list](../order-management/main-objects.md#filter-order-list). Lists that need no filters may have a search box only.

## Search list

Type in the search box. The list updates shortly after you stop typing. What the search covers depends on the list, for example, the number and the customer of a quote. To clear the text, click **✕** in the box.

To move to the search box from the keyboard, press ++slash++ while no text field is active.

## Filter list

To filter a list:

1. Click the filter button to the right of the search box.
1. In the **Filters** panel, select the values you need. Each change applies at once.

    ![Filters panel](../order-management/media/admin-shell-order-list-filters.png){: style="display: block; margin: 0 auto;" }

1. Close the panel.

Filters of different fields work together: the list shows only the records that match all of them. If you select several values of one field, records with any of these values are shown. Depending on the list, date filters offer **Today**, **Last 7 days**, **Last 30 days**, and a custom range.

Each applied filter is shown as a chip next to the search box, for example, **Status: Completed**. If the list is narrow, the filter button shows the number of filters instead of the chips.

* To change a filter, click its chip.
* To remove a filter, click **✕** on its chip.
* To remove all filters, click **Clear filters** in the panel, or **✕** on the filter button.

### Filter by typing

You can add a filter without opening the panel:

1. In the search box, type the name of a field followed by a colon, for example, `status:`. The values of the field are suggested.
1. Select a value with the arrow keys and press ++enter++, or type the value and a space.

![Filter suggestions in search box](media/list-search-suggestions.png){: style="display: block; margin: 0 auto;" }

If there is no such field or value, the text is used as an ordinary search.

## Share filtered list

The applied filters and the current view are kept in the address of the page. Copy the link to open the list with the same filters later or to send it to a colleague. Relative dates stay relative: a link with **Last 7 days** shows the last 7 days on the day it is opened.

## Save filters as view

A view is a named set of filters. The view menu is next to the title of the list. **All** shows the list without filters. Some lists also have built-in views for a daily task, for example, **Waiting for a proposal** in **Quotes**.

To save your own view:

1. Apply the filters you need.
1. In the **Filters** panel, click **Save as view…**.
1. Enter a name and save the view.

The view appears in the view menu. To rename or delete it, open the menu next to the view's name.

When you change the filters of an open view, the view is marked **Modified**. In the view menu, you can then:

* Save the changes to the view. For a built-in view, the change is saved for you only.
* Save the filters as a new view.
* Click **Revert to**, followed by the name of the view, to return to the saved filters.

!!! note
    * The search text is not saved in a view.
    * Your views are stored in the browser. They are not available in another browser or to other users. To share a set of filters, send the link.
    * Filters saved in the filter panels of earlier versions of the lists are not carried over. Create them again as views.

<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../installing-admin-shell">← Installing and using Admin Shell</a>
    <a href="../dashboard-editor">Customizing the dashboard →</a>
</div>

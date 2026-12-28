# Sales Rep Hub

The **Sales Rep Hub** is the workspace for sales representatives. It opens from the **Sales Rep Hub** icon in the header, from the mobile menu, or from the **Sales Rep Hub** section of the account menu, and is available only to users who are sales reps. It gives a rep an overview of their assigned customers and orders, and access to shared sales materials.

![Sales Rep Hub icon in the header](../media/sales-rep-header-icon.png){: style="display: block; margin: 0 auto;" }

!!! note
    The header icon requires the Sales Rep module 3.1017.0 or higher. If a rep does not see it right after signing in, they need to refresh the page.

## Dashboard

The **Dashboard** is the hub's landing page. It shows KPI cards summarizing the rep's activity, top selling products, and available documents: 

![Dashboard](../media/sales-rep-dashboard.png){: style="display: block; margin: 0 auto;" }

The dashboard can be edited by clicking **Edit layout** button:

* Stats widgets can be hidden or made visible again by dragging and dropping to the corresponding field.
* The number of recent orders and top sellers displayed can be set.
* The **Documents library** widget can be hidden and shown:

<div>
  <script async src="https://js.storylane.io/js/v2/storylane.js" data-verify-origin=""></script>
  <div class="sl-embed" style="position:relative;padding-bottom:calc(49.57% + 25px);width:100%;height:0;transform:scale(1)">
    <iframe loading="lazy" class="sl-demo" src="https://app.storylane.io/demo/qrchrtzewywg?embed=inline" name="sl-embed" allow="fullscreen" allowfullscreen style="position:absolute;top:0;left:0;width:100%!important;height:100%!important;border:1px solid rgba(63,95,172,0.35);box-shadow: 0px 0px 18px rgba(26, 19, 72, 0.15);border-radius:10px;box-sizing:border-box;"></iframe>
  </div>
</div>

## Reporting

The **Reporting** page shows the sales, orders, and average order value of the rep's customers, compared with last year. It requires the Sales Rep module 3.1026.0 or higher and Frontend 2.62.0 or higher.

![Reporting](../media/sales-rep-reporting.png){: style="display: block; margin: 0 auto;" }

To view the statistics:

1. In the **Sales Rep Hub** section of the account menu, click **Reporting**.
1. Select a period: **6 months**, **12 months**, **Current year**, or a quarter. **Current year** is selected by default.
1. In the customer dropdown, keep **All my customers** or select one customer.

The page shows:

* **Sales**, **Orders**, and **Average order value** for the period. Each value is compared with the same period last year. If there were no sales last year, the comparison is not shown.
* The current month to date with the projected result at the end of the month. This card is shown only if the period includes the current month.
* The **Monthly sales** and **Average order value** charts. Closed months are pale, and the current month is bright. In **Monthly sales**, a dashed outline shows the projected month end. Hover over a month to see its figures.

To compare a chart with the previous year, turn on **Last year**:

![Last year on the chart](../media/sales-rep-last-year-chart.png){: style="display: block; margin: 0 auto;" }

To see the monthly figures as numbers, click **Show as table**. To open the orders of the customers, click **All orders**.

!!! note
    The statistics include only the orders that the rep created for their customers. Cancelled orders are not counted. A new order can appear in the figures with a delay of several minutes.

## My customers

The **My customers** page lists the customer organizations the rep is assigned to serve:

![My customers](../media/my-customers.png){: style="display: block; margin: 0 auto;" }

The customers can be edited as follows:

![Edit customers](../media/edit-my-customers.gif)

### Call customer

With the Sales Rep module 3.1024.0 or higher, reps can call customers from the hub. The call opens in the default calling app of the device.

To call a customer, click the phone icon in the **Actions** column. On a mobile device, tap **Call customer** on the customer card. If the customer has several phone numbers, select one from the list. If the customer has no phone number, the icon is disabled.

You can also click the phone number in the **Customer information** block of the customer profile.

If the number is saved with an extension, for example **ext. 45**, the extension is dialed after a pause. This requires version 3.1027.0 or higher.

### Send message to customers

A rep can send an email or a push notification to all members of a customer organization. With the Sales Rep module 3.1028.0 or higher, one message can be sent to several customers.

To send a message:

1. On the **My customers** page, click **Send message** above the list. To start with a certain customer already selected, click the envelope icon in the customer row.
1. In the **Customers** field, find and select one or more customers. They appear in the **Recipients** list, where you can remove them one by one or click **Clear all**.
1. Enter a title, if needed, and the message.
1. In **Send via**, select **Email**, **Push notification**, or both.
1. Click **Send**.

    ![Send a message](../media/sales-rep-send-message.png){: style="display: block; margin: 0 auto;" }

Each person receives the message once, even if they are a member of several selected customers.

To write to one customer from their profile, click **Send email** in the **Quick actions** block.

### Customer profile

Click a customer to open their profile. It shows the customer's orders and carts: orders in **New** status, active carts, purchased month to date, orders placed year to date, average order value, and the customer's recent orders:

![Customer profile](../media/customer-profile.png)

With the Sales Rep module 3.1029.0 or higher, the profile also has the **Sales statistics** block. It shows the same figures and charts as the [Reporting](#reporting) page, but for this customer only:

![Sales statistics on the customer profile](../media/sales-rep-customer-sales-statistics.png){: style="display: block; margin: 0 auto;" }

Select a period above the figures. The selected period is remembered in the browser and applies to the profiles of all customers. To open the same customer and period on the **Reporting** page, click **Open in Reporting**.

To move or hide the block, click **Edit layout**, make the changes, and click **Save layout**. If you saved a layout before the block became available, it appears at the end of the left column.

If the Marketing module is installed, the **Available coupons** block lists the public coupons of the store and how many uses each has left. It requires the Sales Rep module 3.1018.0 or higher. To see the full list, click **All promotion coupons**.

The **Customer activity** widget on the same profile shows the customer's web activity from Google Analytics 4. 

The **Summary** tab shows the last login, the total number of visits, the last search term, and the last viewed product, and the **Searches** and **Product views** tabs show the full history. Click **All activity** to open the customer's own activity feed, the same page the [My activity](#my-activity) feed opens for a single customer.

![Customer activity](../media/customer-activity.png)

!!! note
    The **Customer activity** widget needs the Google Ecommerce Analytics module connected to the store. Without it, the profile still shows the order and cart data above, but has no **Customer activity** widget, and **All activity** opens the customer's profile instead of their activity feed.

### Order for several customers

Each sales rep is assigned the customer companies they serve and sees them under **My customers**. To order for a customer, the rep [switches to that company](company-members.md#switch-between-your-companies). Each company has its own cart.

## Tasks

Sales reps can manage their tasks directly from the Sales Rep dashboard and track daily activities and customer follow-ups in the **Tasks** section:

<div>
  <script async src="https://js.storylane.io/js/v2/storylane.js" data-verify-origin=""></script>
  <div class="sl-embed" style="position:relative;padding-bottom:calc(49.57% + 25px);width:100%;height:0;transform:scale(1)">
    <iframe loading="lazy" class="sl-demo" src="https://app.storylane.io/demo/dkzn0sczr1nc?embed=inline" name="sl-embed" allow="fullscreen" allowfullscreen style="position:absolute;top:0;left:0;width:100%!important;height:100%!important;border:1px solid rgba(63,95,172,0.35);box-shadow: 0px 0px 18px rgba(26, 19, 72, 0.15);border-radius:10px;box-sizing:border-box;"></iframe>
  </div>
</div>

The page opens with the tasks due today. To see the tasks for all dates, close the **Due today** chip or click **Reset filters**.

The calendar under **Due dates** marks the days with upcoming, overdue, and completed tasks. Click a day to see only its tasks. Click it again to see all dates.

### Find tasks

To narrow down the task list, use the search box and the filters next to it:

* **Status**: Upcoming, overdue, or completed tasks.
* **Customers**: Tasks of one or several customers. Type in the list to find a customer.
* **Priorities**: From **Lowest** to **Highest**.

The filters work together. Each selected value is shown as a chip above the list. Close a chip to remove its filter, or click **Reset filters** to remove all of them.

When you create or edit a task, you can select its **Customer** and **Priority**. Both are also shown as columns in the task list.

!!! note
    The customer and priority columns and filters require the Frontend 2.62.0 or higher, the Sales Rep module 3.1020.0 or higher, and the Task Management module 3.1007.0 or higher. The customer list shows up to 1,000 customers.

## Document library

The **Document library** page lists the sales materials that are available to the rep with advanced permissions, for example product images, brochures, and price sheets.

The rep can browse and search the list, then open or download any accessible document. The uploaded documents are organized into categories. Supported file types are JPEG, PNG, ZIP, PDF, WEBP, XLS, TXT, and DOC:

![Document library](../media/document-library.png)

![Readmore](../media/readmore.png){: width="20"} [Uploading documents to the library](/platform/user-guide/latest/sales-rep/document-library)


## My activity

The **Activity** section shows a merged, newest-first feed of what the rep's customers did: orders placed and customer assignments, plus, when analytics is connected, searches, product views, and sign-ins. Each category has its own tab with a counter, and the rep can filter the feed by customer, category, or date period:

![My activity](../media/my-activity.png){: style="display: block; margin: 0 auto;" }

!!! note
    The searches, product views, and sign-ins tabs need Google Analytics 4 connected to the store.



<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../overview">← Personal and corporate accounts</a>
    <a href="../dashboard">Dashboard →</a>
</div>
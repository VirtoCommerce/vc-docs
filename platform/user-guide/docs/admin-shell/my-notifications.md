# View My Notifications

The **My notifications** page of Admin Shell lists all your notifications, for example about finished index builds, exports, and background jobs. Use it to find a notification that is no longer in the bell.

The page is available with Admin Shell 3.1109.0 and higher.

## Open page

The page is not in the main menu. Open it in one of the following ways:

* Click the bell in the main menu, then click **View all notifications**:

    ![View all in bell](media/notification-bell-view-all.png){: style="display: block; margin: 0 auto;" }

* On the **Home** page, click **View all** in the **Alerts and Notifications** widget:

    ![View all in widget](media/alerts-widget-view-all.png){: style="display: block; margin: 0 auto;" }

* Press ++ctrl+k++ and type **My notifications**.

!!! note
    An administrator can hide the **Alerts and Notifications** widget in the [Dashboard Editor](dashboard-editor.md).

## Read notifications

The page shows 20 notifications at a time, the newest first. It updates live, without a refresh.

![My notifications](media/my-notifications.png){: style="display: block; margin: 0 auto;" }

For each notification, you see:

* **Status**: **Failed**, **Canceled**, **Succeeded**, **Running**, or **Info**.
* **Notification**: The title and the description. An unread notification has a dot and a bold title.
* **Date**: The date and time of the notification.

Click a notification to mark it as read. Some notifications also open a related page, for example the [progress of a background job](background-jobs.md#follow-job-progress).

## Mark notifications as read

You can mark notifications as read without opening them:

* To mark one notification, click **Mark as read** in its row.
* To mark all notifications, click **Mark all as read** in the toolbar.
* To dismiss an alert in the **Alerts and Notifications** widget, click **✕**. The notification is marked as read and stays on the **My notifications** page.

The page shows your own notifications only. How long they are kept is described in [Notification history](background-jobs.md#notification-history).

!!! note
    **My notifications** is different from the [Notifications](../notifications/overview.md) module, where administrators manage the emails and text messages sent to customers.

<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../background-jobs">← Running background jobs</a>
    <a href="../../catalog/overview">Catalog module overview →</a>
</div>

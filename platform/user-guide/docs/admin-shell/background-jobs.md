# Run Background Jobs

In Admin Shell, the **Background jobs** page lists the jobs registered on the Platform. You can start a job that is available for a manual run, pass it a payload, and follow its progress until it ends. You can also cancel a job while it runs. This works the same way on every job engine: Hangfire, RabbitMQ, and In-Memory.

Use it for maintenance work that support or administrators start on demand, for example a data transfer or a reindex, without calling the API.

The page is available with:

* Background Jobs module 3.1056.0 and higher.
* Platform 3.1114.0 and higher.
* Admin Shell 3.1103.0 and higher. Update Admin Shell before the Background Jobs module. With an older Admin Shell installed, the Platform does not load the Background Jobs module.

Background Jobs module 3.1057.0 and higher requires Admin Shell 3.1110.0 or higher.

## Permissions

The page and its actions are controlled by the following permissions:

| Permission | What the user can do |
| --- | --- |
| background-jobs:access | See **Background jobs** in the menu. |
| background-jobs:read | View the list of registered jobs. |
| background-jobs:execute | Start a job. |
| background_jobs:manage | Follow the status of a job and cancel it. |

!!! warning
    The **background-jobs:execute** permission lets a user start any job available for a manual run with a payload they write. Some system jobs, such as removing documents from the search index, are available by default. Grant this permission to administrators only.

## Start job

To start a job:

1. Click **Settings** in the main menu.
1. Select **Background jobs** in the **Configuration** menu. The list opens with the **Triggerable only** filter, so it shows only the jobs you can start. Clear the filter to see every registered job, including internal jobs that cannot be started manually.

    ![Background jobs list](media/background-jobs-list.png){: style="display: block; margin: 0 auto;" }

1. Select a job and click **Run** in the toolbar.
1. In the **Payload (JSON)** field, enter the job parameters as JSON. Leave the field empty to run the job with its default payload.

    ![Run job with payload](media/background-jobs-run.png){: style="display: block; margin: 0 auto;" }

1. Click **Run** in the toolbar of the **Run** blade.

The job is queued, and its progress blade opens. If the payload is not valid JSON, an error message names the problem and no job is started.

## Follow job progress

The progress blade updates live while the job runs. It shows:

* **Status**: **Queued**, **Running**, **Succeeded**, **Failed**, or **Canceled**. A queued job waits for a worker to pick it up.
* The current step and message that the job reports, with a progress bar.
* **Processed**: the number of processed items out of the total.
* **Attempt**: the current attempt out of the allowed attempts, for example **1 of 4**.
* **Elapsed**: the time since the attempt started.
* **Error**: the reason a job failed.

![Job progress](media/background-jobs-progress.png){: style="display: block; margin: 0 auto;" }

If an attempt fails and a retry is left, the job stays open with the message **Attempt 1 of 4 failed, retrying** and the error. The job is marked **Failed** only when its last attempt fails.

When the job ends, the blade shows its outcome and the final counts:

![Job succeeded](media/background-jobs-succeeded.png){: style="display: block; margin: 0 auto;" }

You can close the blade at any time. The job keeps running, and its entry in the notification bell opens the same progress blade from any workspace, including the dashboard. The pop-up message of the job closes as a success, an error, or a warning for a canceled job.

!!! note
    After a page reload, the bell loads the 10 most recent notifications, unread first. If you have 10 or more unread notifications, a running job may be missing from the bell until it reports its next update.

## Notification history

Each user has a private notification history in the bell. It requires Platform 3.1114.0 or higher and the **Background Jobs** module version 3.1056.0 or higher. This feature is not included in Stable 16.

Notifications of a job go only to the user who started it. Other users, including administrators, do not see them.

![Notification bell with finished job](media/notification-bell-history.png){: style="display: block; margin: 0 auto;" }

The history works as follows:

* A job has one entry. It is updated while the job runs and keeps the final outcome, including the error of a failed job.
* The history survives a page reload. When the Platform uses Redis, the history also survives a restart and is the same on every Platform instance.
* A user keeps the 100 most recently updated notifications. Each one is kept for 7 days after its last update. An administrator of the Platform can change both limits in [PushNotifications settings](/platform/developer-guide/latest/Configuration-Reference/appsettingsjson#pushnotifications).
* When you close the bell, its entries are marked as read. They stay in the history. **Mark all as read** affects only your own notifications.
* The **Alerts and Notifications** widget on the dashboard lists unread notifications only.
* With Admin Shell 3.1109.0 and higher, the [My notifications](my-notifications.md) page lists the whole history.

## Cancel job

To stop a running or queued job, click **Cancel** in the toolbar of the progress blade. The status changes to **Canceled**, and the blade keeps the counts the job reached:

![Job canceled](media/background-jobs-canceled.png){: style="display: block; margin: 0 auto;" }

Keep in mind that:

* A job stops at the next point where it checks for cancellation, so it can process a few more items after you click **Cancel**.
* A job that has already finished cannot be canceled.
* With RabbitMQ on several Platform instances, cancellation needs Redis to reach every instance.

To make a job of your own module available on this page and report its progress, see [Background jobs extensibility](https://docs.virtocommerce.org/platform/developer-guide/Fundamentals/Background-Jobs/extensibility/#triggerable-jobs) in the developer guide.

<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../dashboard-editor">← Customizing the dashboard</a>
    <a href="../my-notifications">Viewing my notifications →</a>
</div>

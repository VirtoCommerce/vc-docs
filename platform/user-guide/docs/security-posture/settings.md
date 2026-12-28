# Settings

To configure the **Security Posture** module:

1. Click **Settings** in the main menu.
1. In the search field, type **Security Posture** to find the settings related to the module.
1. Change the settings described below.
1. Click **Save** in the toolbar.

## General settings

The general settings control scans, history, and rule checks. Schedules are cron expressions in UTC.

| Setting | Default value | Description |
| --- | --- | --- |
| Security Posture is on | On | Turns the automatic scans on or off. Manual scans and the **Security** screens stay available. |
| Scheduled assessment | On | Turns the scheduled scan on or off. |
| Assessment schedule (cron) | `0 3 * * *` | When the scheduled scan runs. |
| Target score | 85 | The target score shown on the **Security posture** screen. |
| Keep history (days) | 395 | How long the scan history is kept. The minimum is 30 days. Findings and their history are not deleted. |
| Check rule sources | On | Turns the check of rule sources on or off. |
| Rule source check schedule (cron) | `0 * * * *` | When the rule sources are checked. |
| Lab emulator | Off | Allows demo scenarios with emulated data. Keep it off in production. |

## Security Guard settings

The following settings apply in the **Protect** mode. In this mode, only an operator can change them. The mode itself is changed on the [Security Guard screen](security-guard.md#change-mode).

| Setting | Default value | Description |
| --- | --- | --- |
| Trusted integrations | Empty | OAuth client IDs of the integrations allowed to make risky changes, separated by commas. |
| Sign-in attempts per minute | 10 | The number of failed password sign-ins per minute allowed for one IP address and user name. |
| Security changes per minute | 60 | The number of changes to users, roles, API keys, and OAuth applications allowed for one user per minute. |

The limits are counted on each Platform instance separately. Requests over the limit receive the 429 status.

## Security emails

With the Notifications module installed, Security Posture sends the following emails:

| Email | When it is sent | Recipients |
| --- | --- | --- |
| New findings | After a scan that found new critical or high findings. | Security officers |
| Stopped change | When Security Guard stops a change in **Protect**. | Security officers and approvers |
| Emergency access | When someone opens emergency access. | Security officers and approvers |
| Request for approval | When someone asks for temporary access or for leaving **Protect**. | Approvers, except the requester |
| Daily digest | Every day at 08:00 UTC, if there is something to report. | Security officers and approvers |
| Weekly digest | Every Monday at 08:00 UTC in **Observe**, if there is something to report. | Security officers and approvers |

Security officers are users with the **security-posture:manage** permission, and approvers are users with **security-posture:approve**. While nobody has these permissions through a role, administrators receive the emails.

To check the delivery, open **Security** > **Security posture**, find the **Security emails** task in the setup, and click **Send a test email**.

The following settings control the emails. In the **Protect** mode, only an operator can change them.

| Setting | Default value | Description |
| --- | --- | --- |
| Send security emails | On | Turns the security emails on or off. |
| Additional recipients | Empty | More email addresses, separated by commas. Requests for approval are not sent to them. |
| Lowest severity to email | Medium | The lowest severity of a new finding that is emailed: **Critical**, **High**, or **Medium**. Medium findings are sent in the daily digest. |
| Daily digest schedule (cron) | `0 8 * * *` | When the daily digest is sent. |
| Weekly digest schedule (cron) | `0 8 * * 1` | When the weekly digest is sent. |
| Back office address for links | Empty | The back office address used for links in the emails. Without it, the emails have no links. |

If you copy databases between environments, set the back office address in the configuration as `SecurityPosture:Notifications:BackofficeUrl` instead. It takes precedence over the setting.

You can edit the [templates](../notifications/notification-templates.md) of the emails: **SecurityPostureFindingsEmailNotification**, **SecurityPostureGuardEmailNotification**, and **SecurityPostureDigestEmailNotification**. The default templates are in English only.


<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../compliance-and-rules">← Compliance and rules</a>
    <a href="../../seo/overview">SEO module overview →</a>
</div>

# Settings

To configure notification settings:

1. Click **Settings** in the main menu.
1. In the search field of the next blade, type **Notifications** to find the settings related to the module:

    ![Notification settings](media/settings.png){: style="display: block; margin: 0 auto;" }

1. As you can see, the notifications-related settings belong to various modules:

    * [Back-in-Stock module.](../back-in-stock/settings.md)
    * [Cart module.](../cart/settings.md)
    * [Orders module.](../order-management/settings.md)
    * [Task Management module.](../tasks/settings.md)
    * [Webhooks module.](../webhooks/settings.md)

1. Configure the settings and click **Save** in the toolbar.

Your modifications have been applied.

## Content and journal retention

Starting with Notifications module 3.1022.0, the rendered content of each message is stored encrypted and separately from the [notification log](notification-log.md#message-content-in-the-log). The following settings control how long the content and the log entries are kept. Type **Notifications** in the search field to find them.

| Setting | Default value | Description |
| --- | --- | --- |
| Content retention, minutes | 1440 | How long the content of a message is kept after a failed send, for retries and resend. The content is deleted as soon as the message is sent. |
| Sensitive content retention, minutes | 60 | Content retention for notification types that carry a password reset link, a sign-in code or an invitation. Keep it no longer than those links and codes are valid. |
| Sensitive notification types | 4 types (MFA sign-in, seller password reset and seller invitations) | Additional notification types whose content carries a secret. The built-in password reset, two-factor, phone change, confirmation and invitation types are already treated as sensitive. Add your own types that contain a code, a sign-in link or an invitation link. |
| Delete expired content | On | Runs a background job that deletes message content past its retention. Log entries are kept. |
| Expired content cleanup schedule | `0 * * * *` | The schedule of the job that deletes expired content. The default runs every hour. |
| Delete old journal entries | On | Runs a background job that deletes log entries older than the journal retention period. |
| Journal retention, days | 396 | How long log entries are kept. The default is about 13 months. |
| Journal cleanup schedule | `0 3 * * *` | The schedule of the job that deletes old log entries. The default runs daily at 03:00 UTC. |

!!! note
    The content cannot be stored unencrypted, and no setting returns the previous behavior. If you run several Platform instances, they must share the Data Protection key ring in Redis. Otherwise, a message rendered on one instance cannot be delivered by another and fails with "Content unavailable".

## Email attachments

Attachments are added to emails by the code of your solution. Notifications module 3.1027.0 and higher requires Platform 3.1113.0 or higher and controls where the attachments are read from:

* Files in the asset storage of the Platform are read from the storage.
* Other `http` and `https` files are downloaded from public hosts or from the internal hosts you allow. The download does not use a system proxy.
* Local files are read only from the folders you allow.

If your solution attaches local files or files from internal hosts, add them to the configuration before you update the module:

```json title="appsettings.json"
"Notifications": {
  "Attachments": {
    "MaxSize": 20971520,
    "AllowedLocalPaths": [ "App_Data/Attachments" ],
    "AllowedInternalHosts": [ "files.internal" ]
  }
}
```

| Option | Default value | Description |
| --- | --- | --- |
| MaxSize | 20971520 | The maximum size of one attachment, in bytes (20 MB). Set it to 0 to turn the limit off. |
| AllowedLocalPaths | Empty | Folders that local files can be attached from. A relative path starts from the current folder of the Platform. Network folders are not supported. |
| AllowedInternalHosts | Empty | Names or IP addresses of the internal hosts that files can be downloaded from. |

An email with an attachment that is too large or not allowed is not sent. The [notification log](notification-log.md) shows it as failed. The same rules apply when you resend an email.

<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../notification-templates">← Notification templates</a>
    <a href="../../page-builder/overview">Page Builder module overview→</a>
</div>
# Overview

Virto Commerce provides a customizable logic for managing and sending end user notifications via different channels, such as email or text messages. This guide will explain technical details of the notifications logic data model and outline some basic development scenarios.

## Notification data model

The chart below shows how notification data is sent:
![Notification data model](media/data-model.png){: style="display: block; margin: 0 auto;" }

Each notification sent by the system is represented with an individual notification type. Each Notification type, in its turn, can contain multiple notification templates, each being individual per language.

At the time of sending, the system converts the object belonging to a specific notification type and having a notification template into a notification message, and then forwards it through one of the channels, e.g. email or text.

For data modeling purposes, the notification data model contains the following elements:

* **Notification type:** A custom class derived from `EmailNotification` or `SmsNotifcation`. The type defines a set of attribute data properties that can be used when rendering a specific instance of the notification type and notification template into the resulting Notification message.

* **Notification template:** Houses notification content with syntax based on [Liquid by Shopify](https://shopify.github.io/liquid/). The Liquid elements in templates act as placeholders: just before the message is sent to the recipient, Liquid is replaced and interpreted using the data taken from properties, which in their turn come from the incoming notification type instance; the data is then output into the resulting message text.

	!!! note
		To edit the notifications sent from your store, you can [provide basic customization](/platform/user-guide/latest/notifications/notification-templates) to your notification templates.

* **Notification message:** The resulting text or email message scheduled or sent by a specific sender and stored in the notification feed within the system.

## Message content isolation

Starting with Notifications module 3.1022.0, the rendered content of a message (email body, SMS text) is not stored in the notification journal. The module encrypts it with ASP.NET Core Data Protection and stores it in the `NotificationMessageContent` table. The delivery job decrypts the content, passes it to the sender, and deletes it after a successful send. Delivery runs through the Background Jobs module, and a job payload carries only the message ID.

The journal, its REST API, search and change events see only the marker `[REDACTED] content-ref:{messageId}` in `Body` (email) or `Message` (SMS). Both properties are marked obsolete with the `VC0016` diagnostic.

If your module sends or extends notifications:

* In a custom sender or job, read the content with `INotificationMessageContentService.TryRestoreAsync`, not from `Body` or `Message`. The method returns `false` when the content has expired, was deleted or redacted, or cannot be decrypted.
* In a custom message kind, override `NotificationMessage.GetRenderedContent()` and `SetRenderedContent(string)` so that its content is isolated too. A kind that does not override them is stored as is.
* Mark a notification type whose content carries a secret, such as a code or a sign-in link, with the `[SensitiveNotification]` attribute. Its content is then kept only for the sensitive retention period (60 minutes by default) instead of 24 hours.
* To resend journal messages, use `INotificationMessageResendService`. A resend works only while the content is kept. Otherwise, `POST api/notifications/scheduleresend` returns `409 Conflict`.

!!! warning "Upgrading"
    * Multi-instance installations must share the Data Protection key ring in Redis. Otherwise, an instance cannot decrypt content written by another one, and the message fails with `Content unavailable`.
    * Journal entries older than 396 days are deleted by a daily job. To keep them, turn off `Notifications.Journal.RetentionEnabled` or raise `Notifications.Journal.Retention` before upgrading.
    * Messages created before the upgrade keep their content in the journal. After the messages pending at the upgrade have been delivered, run the redaction script for your database from the [module README](https://github.com/VirtoCommerce/vc-module-notification#message-content-isolation).

![Readmore](media/readmore.png){: width="25"} [Notification settings](/platform/user-guide/latest/notifications/settings)

<br>
<br>

![Readmore](media/readmore.png){: width="25"} [Notifications module overview](/platform/user-guide/latest/notifications/overview)

![Readmore](media/readmore.png){: width="25"} [Scriban Liquid Reference](https://github.com/scriban/scriban/blob/master/doc/liquid-support.md)


<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../../Dynamic-Properties/using-DynamicPropertyAccessor">← Accessing dynamic properties in code</a>
    <a href="../registering-new-notification-type">Registering new notification type →</a>
</div>

# Notification Log

You can view a log of:

* All the notifications sent via the **Notification activity feed**.
* A specific notification via the **Notification log** widget.

Try our interactive demo to explore key features in action:

<div>
  <script async src="https://js.storylane.io/js/v2/storylane.js"></script>
  <div class="sl-embed" style="position:relative;padding-bottom:calc(49.57% + 25px);width:100%;height:0;transform:scale(1)">
    <iframe loading="lazy" class="sl-demo" src="https://virtocommerce.storylane.io/demo/z3mozl5lnkxw?embed=inline" name="sl-embed" allow="fullscreen" allowfullscreen style="position:absolute;top:0;left:0;width:100%!important;height:100%!important;border:1px solid rgba(63,95,172,0.35);box-shadow: 0px 0px 18px rgba(26, 19, 72, 0.15);border-radius:10px;box-sizing:border-box;"></iframe>
  </div>
</div>

## Message content in the log

Starting with Notifications module 3.1022.0, the log no longer shows the text of sent emails and SMS messages. Rendered notifications often contain secrets, such as password reset links, sign-in codes and invitation links. The module stores this content encrypted in a separate place and deletes it after successful delivery. In the log, the message body shows `[REDACTED] content-ref:{message ID}` instead.

The notification details show the sender, recipient, sending attempts, and subject, without the message text:

![Notification details without message content](media/notification-info-without-content.png){: style="display: block; margin: 0 auto;" }

In Admin Shell, the **Notification activity** list shows the same information:

![Notification activity in Admin Shell](media/notification-activity-admin-shell.png){: style="display: block; margin: 0 auto;" }

The log still shows that a message was sent: its type, recipient, status, dates and error. Because of this change:

* The **Search in body** filter and the message body preview are no longer available in the log. The template preview with sample data works as before.
* You can resend a message only while its content is kept. The content of a successfully sent message is deleted at once. After a failed send, the content is kept for 60 minutes for messages that carry a secret and for 24 hours for other messages. When the content is no longer available, trigger the original action again, for example request a new password reset.
* Log entries older than 396 days (about 13 months) are deleted by a daily background job.

You can change these periods in the [notification settings](settings.md#content-and-journal-retention).

!!! warning "After upgrading"
    Messages created before the upgrade keep their content, including reset links and codes, in the log until you redact them. After the messages pending at the upgrade have been delivered, ask your administrator to run the redaction script for your database from the [Notifications module documentation](https://github.com/VirtoCommerce/vc-module-notification#message-content-isolation). The script replaces the old content with `[REDACTED]`. A redacted message cannot be resent.

    To keep log entries for longer than 396 days, change the journal retention settings before upgrading.

<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../notification-layouts">← Notification layouts</a>
    <a href="../notification-templates">Notification templates →</a>
</div>
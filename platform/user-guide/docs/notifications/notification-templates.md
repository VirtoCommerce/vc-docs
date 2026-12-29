# Notification Templates

Templates are containers that hold all the content for your notification, i.e. the message you send to your customer. 

To add a new notification template:

1. Click **Notifications** in the main menu.
1. In the next **Notifications** blade, click **Notification list**.
1. In the next blade, select the required notification.  
1. In the next blade, click the **Templates** widget to open the **Manage notification templates** blade. The list of available templates appears.

	!!! info
		The **predefined** label means that this notification template is supplied out of the box. If you make changes to it and then save it, it will be replaced with your modified version, but the system will warn you:
		
		![Predefined notification warning](media/warning-for-predefined-template.png){: style="display: block; margin: 0 auto;" width="600"}
		
		The defaults can be restored any time by clicking **Restore** in the toolbar.

1. Click **Add** in the toolbar.

	![Notification template list](media/notification-template-path.png){: style="display: block; margin: 0 auto;" }

1. In the next blade, configure your template. In full-screen mode, you won’t need to switch between the **Template** and **Preview** tabs:

	![Notification template options](media/template-fields.png){: style="display: block; margin: 0 auto;" }

	!!! warning
		The only way to create a new template for the notification you are working with is to create one for a different language. If you create a new template with the same language as the current template, such as Default or EN-US, it will override the current template.

	In case of errors, you will see a detailed report on them:

	Click **Send test email** in the toolbar to send the preview notification to the specified email address, then confirm your action.

1. Click **OK** to save the changes.

You template has been added to the templates list.

## Translation keys in templates

The `translate` filter inserts a text from the translations of the template language by its key, for example `{{ 'order.subject' | translate: language }}`. With Notifications module 3.1028.0 and higher, use plain keys only: names separated by dots, with an optional `$.` prefix, `['name']`, or `[0]`. Keys with JSONPath filters, wildcards, or `..` are shown in the message as written. After the update, preview your customized templates and replace such keys.

## Images in invoice PDF template

The invoice PDF template is managed in the same way as other notification templates. With Order module 3.1030.0 and higher, the PDF does not load external images, styles, and fonts by default. Embed the images in the template as `data:` URIs:

```html
<img src="data:image/png;base64,iVBORw0KGgo..." alt="Logo" />
```

Embedded images are shown on every operating system and render faster. If your template must use images from a public address, see [Invoice settings](../order-management/settings.md#invoice-settings).


<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../notification-log">← Notification log</a>
    <a href="../settings">Settings →</a>
</div>
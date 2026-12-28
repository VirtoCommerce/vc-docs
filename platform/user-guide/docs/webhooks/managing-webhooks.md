# Manage Webhooks

Managing Webhooks includes:

* [Creating new webhooks.](managing-webhooks.md#create-webhook)
* [Editing webhooks.](managing-webhooks.md#edit-webhook)
* [Deleting webhooks from the list.](managing-webhooks.md#delete-webhook)


## Create webhook

To create a new webhook:

1. Click **Webhooks** in the main menu.
1. The next blade displays the list of existing webhooks. Click **Add** in the toolbar.
1. In the next blade, fill in the following fields:

    ![New webhook](media/new-webhook.png){: style="display: block; margin: 0 auto;" width="700"}

1. Click **Save** in the toolbar to save the changes.

Your new webhook appears in the webhook list.

With Webhooks module 3.1009.0 and higher, the following rules apply:

* **URL**: Enter an absolute `http` or `https` address. The address must be public. To send notifications to an internal system, ask an administrator to [allow its host](settings.md#delivery-and-payload-options). Enter the final address, because redirects are not followed and count as a failed delivery.
* **Additional fields**: Select the fields from the list. If you create webhooks through the API, use exact property names or dotted paths, for example `Address.City`. The names are case-sensitive, and each one can be used once. The `Id`, `ObjectType`, and `__Previous` fields are always sent, so you do not need to add them.

!!! note
    You can create any reasonable number of webhooks you need to track all kinds of events.

## Edit webhook

To edit a webhook:

1. Click **Webhooks** in the main menu.
1. In the next blade, click the required webhook.
1. Edit it in the next blade.
1. Click **Save** in the toolbar to save the changes.

The modifications have been applied.

The saved password, Bearer token, or custom header value is shown as `********`. Leave it as is to keep the current value, or type a new value to replace it.

!!! note
    After you update the module to version 3.1009.0 or higher, check the webhooks that use JSONPath expressions as additional fields. Such webhooks are not sent until you replace the expressions with property names or dotted paths.

## Delete webhook

To delete a webhook:

1. Click **Webhooks** in the main menu.
1. In the next blade, check the required webhook.
1. Click **Delete** in the toolbar.
1. Confirm your action.

The webhook has been deleted.

## Warning Message

Upon updating the Virto Commerce Platform, users employing webhooks with multiple event subscriptions in previous versions may encounter the following warning message:

![Warning message](media/warning.png){: style="display: block; margin: 0 auto;" }

You can continue using such a webhook as before, although **you will not be able to edit it**. However, we recommend that you remove such webhooks and replace them with new ones. 


<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../overview">← Webhooks module overview</a>
    <a href="../settings">Settings →</a>
</div>
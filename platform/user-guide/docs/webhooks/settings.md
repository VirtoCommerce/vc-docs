# Settings

To configure the **Webhooks** module settings:

1. Click **Settings** in the main menu.
1. In the search field of the next blade, type **Webhooks** to find the settings related to the module.
1. Click **General** to configure the following settings:

    ![Settings](media/settings.png){: style="display: block; margin: 0 auto;" }

1. Click **Save** in the toolbar to save the changes.

The settings have been saved.

The following settings are available:

| Setting | Default value | Description |
| --- | --- | --- |
| Number of retry attempts to send the webhook notification in case the first attempt fails | 3 | How many times a failed notification is sent again. The intervals between the attempts grow exponentially. |
| Latest error count | 5 | How many recent errors are kept for each webhook. |
| Receiver response limit, bytes | 65536 | How much of the receiver's response is read and kept in the log. The maximum is 10485760 (10 MB). Available with Webhooks module 3.1009.0 and higher. |

## Delivery and payload options

Webhooks module 3.1009.0 and higher requires Platform 3.1113.0 or higher. It sends notifications directly, without a system proxy, and to public addresses only. If a receiver is in your internal network, for example an ERP system, add its host to the configuration before you update the module:

```json title="appsettings.json"
"Webhooks": {
  "AllowedInternalHosts": [ "erp.internal" ],
  "ExcludedPayloadProperties": [ "TaxNumber" ],
  "ExcludedPayloadPaths": {
    "VirtoCommerce.CustomerModule.Core.Model.Contact": [ "$.Addresses[*].Phone" ]
  }
}
```

| Option | Default value | Description |
| --- | --- | --- |
| AllowedInternalHosts | Empty | Host names or IP addresses of internal receivers. |
| ExcludedPayloadProperties | Empty | Names of the properties that are never sent, at any level of the payload. |
| ExcludedPayloadPaths | Empty | JSON paths that are never sent, grouped by the full name of the entity type. Use `*` for all types. |

Account credentials are never sent. Your values are added to this built-in list. Excluded properties are not offered when you edit a webhook.


<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../managing-webhooks">← Managing webhooks</a>
    <a href="../../white-labeling/overview">White Labeling module overview →</a>
</div>
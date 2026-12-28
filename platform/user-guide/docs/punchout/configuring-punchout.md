# Configure Punchout

To connect a procurement system, add an integration to the Platform configuration and turn on punchout for the store.

## Prerequisites

Before configuring the module, make sure you have:

* Virto Commerce Platform 3.1097.0 or higher.
* The **Punchout** module 3.1000.0 or higher installed. Organization mapping, order updates, and order cancellations require 3.1001.0 or higher.
* Frontend 2.61.0 or higher.
* A store with a URL or a secure URL specified. The module uses it to build the address of the punchout start page.
* Access to the Platform configuration, for example the **appsettings.json** file or environment variables.

## Add integration

To add an integration:

1. Add the `Punchout` section to the Platform configuration:

    ```json title="appsettings.json"
    {
      "Punchout": {
        "Configurations": [
          {
            "Id": "my-config",
            "StoreId": "B2B-store",
            "SenderDomain": "NetworkId",
            "SharedSecret": "<strong-random-secret>",
            "AllowedReturnUrls": [
              "https://procurement.example.com/punchout/checkout*"
            ],
            "TokenLifeTime": "00:15:00",
            "SessionLifeTime": "04:00:00",
            "DefaultShipmentMethodCode": "FixedRate",
            "DefaultPaymentMethodCode": "DefaultManualPaymentMethod",
            "UpdatableOrderStatuses": [ "New", "Pending" ]
          }
        ]
      }
    }
    ```

1. Replace the values with your own. The properties are described [below](#integration-properties).
1. Restart the Platform.

!!! warning
    The configuration is validated when the Platform starts. If an integration has no `Id`, `StoreId`, or `SharedSecret`, or if two integrations share the same `Id` or `SharedSecret`, the Platform does not start.

!!! note
    Do not commit the shared secret to source control. Store it in an environment variable or in a secret store.

### Integration properties

Each integration has the following properties:

| Property | Default | Description |
| --- | --- | --- |
| `Id` | Required | Unique identifier of the integration. Do not change it while punchout sessions are active. |
| `StoreId` | Required | Store that opens for the buyer. |
| `SharedSecret` | Required | Secret that the procurement system sends in `Header/Sender/Credential/SharedSecret`. The Platform finds the integration by this value, so it must be unique. |
| `SenderDomain` | Not checked | Expected `domain` attribute of `Header/Sender/Credential`. |
| `AllowedReturnUrls` | Any URL | Addresses to which the requisition may be returned. Enter an exact URL or a prefix that ends with `*`. |
| `TokenLifeTime` | `00:15:00` | Time during which the start page address can be opened. It works only once. |
| `SessionLifeTime` | `04:00:00` | Time the buyer has to shop and return the requisition. |
| `DefaultShipmentMethodCode` | Empty | Shipping method of the created orders. If it is empty or not available for the order, the shipment has no shipping method. |
| `DefaultPaymentMethodCode` | Empty | Payment method of the created orders. If it is empty or not available for the store, the payment has no payment method. |
| `UpdatableOrderStatuses` | `New`, `Pending` | Order statuses in which the procurement system can update or cancel the order. Used with version 3.1001.0 and higher. |
| `HandlerTypeName` | Default handler | Name of a custom handler that changes how this integration works. |

![Readmore](media/readmore.png){: width="25"} [Customizing an integration in code](https://github.com/VirtoCommerce/vc-module-punchout#readme)

## Enable punchout for store

Punchout is off by default. To turn it on for a store:

1. Click **Stores** in the main menu.
1. In the next blade, select the required store.
1. In the next blade, click the **Settings** widget.
1. Turn on **Punchout Enabled**.
1. Click **OK**, then **Save** in the previous blade.

While the setting is off, the Platform rejects setup requests, requisitions, and purchase orders for this store.

## Connect procurement system

In the procurement system, enter:

* The Platform address for both setup requests and purchase orders: `https://{platform-url}/api/punchout/cxml`.
* The shared secret of the integration, and the sender domain if you set `SenderDomain`.
* The sender identity. [Map the same identity](mapping-users-and-organizations.md) to an account or an organization on the Platform.

## Permissions

Assign the following permissions to the users who manage the mappings:

| Permission | Description |
| --- | --- |
| `punchout:access` | Open the Punchout module. |
| `punchout:read` | View user and organization mappings. The mapping widgets are visible only with this permission. |
| `punchout:create` | Create mappings. |
| `punchout:update` | Edit mappings. |
| `punchout:delete` | Delete mappings. |

## Troubleshoot setup requests

The HTTP status of a response is always `200 OK`. Read the result from the `Status` element of the cXML document:

| cXML status | Cause |
| --- | --- |
| `200` | The request is accepted. The response contains the start page address. |
| `400` | The document is not valid cXML, required data such as the email of the end user is missing, or the return URL is not in `AllowedReturnUrls`. |
| `401` | The shared secret or sender domain is wrong, the identity has no active mapping, or the end user is not found in the mapped organization or is found more than once. |
| `450` | The type of the cXML request is not supported. |
| `500` | Punchout is off for the store, the store has no URL, or another error occurred. |

<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../overview">← Punchout module overview</a>
    <a href="../mapping-users-and-organizations">Mapping users and organizations →</a>
</div>

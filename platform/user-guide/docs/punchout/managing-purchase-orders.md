# Purchase Orders

After a requisition is approved, the procurement system sends the purchase order to the Platform as a cXML `OrderRequest`. The `type` attribute of the request defines what happens:

| Type | Result | Punchout module |
| --- | --- | --- |
| `new` | A customer order is created. This is the default type. | 3.1000.0 and higher |
| `update` | The customer order is changed. | 3.1001.0 and higher |
| `delete` | The customer order is cancelled. | 3.1001.0 and higher |

You process the created orders in the **Orders** module like any other order. The number of the purchase order is saved in the customer order, and the number of each purchase order line is saved in the matching order line.

## New order

The customer order is created from the requisition that the buyer returned, not from the current cart or catalog:

* The prices are the ones that were sent to the buyer. They are not calculated again.
* The SKU, currency, quantity, and unit price of each line must match the requisition. Otherwise, the purchase order is rejected.
* Each line must have a unique `lineNumber` and the `SupplierPartAuxiliaryID` that was sent in the requisition. Otherwise, the purchase order is rejected.
* The shipping and billing addresses are taken from the purchase order.
* The shipping and payment methods are taken from the [integration properties](configuring-punchout.md#integration-properties).
* With a user mapping, the customer of the order is the mapped user. With an organization mapping, it is the end user named in the purchase order, and the order belongs to the mapped organization.

With version 3.1001.0 and higher, one purchase order can include items from several punchout sessions, and the items of one session can be split between purchase orders. With an organization mapping, these can be sessions of different employees. Each requisition item can be ordered by only one purchase order.

## Order update

An update contains the full new content of the purchase order. The Platform compares it with the customer order by line numbers:

* Quantities are changed. They must be whole numbers.
* Lines that are missing from the update are removed from the order.
* New lines are added if their items were returned in a requisition and are not ordered yet.
* The shipping and billing addresses are replaced.
* The order totals and the payment amount are recalculated. The shipping price does not change.

The SKU and the unit price of an existing line cannot be changed. The customer of the order also stays the same.

An update is rejected if the customer order:

* Is cancelled.
* Has a status that is not listed in `UpdatableOrderStatuses`. By default, only **New** and **Pending** orders can be updated.
* Has an authorized, captured, or refunded payment.

If the original purchase order was rejected and no customer order exists, the update is processed as a new order.

## Order cancellation

When the procurement system deletes a purchase order, the customer order is not deleted. It gets the **Cancelled** status, and the cancellation of its payments is requested. The items can then be ordered by another purchase order.

The cancellation is rejected if the order status is not listed in `UpdatableOrderStatuses`. Processed payments do not block it, so check whether a refund is needed.

## Repeated requests

Procurement systems can send the same document again, for example after a network failure. A repeated request does not create a second order: the Platform returns the result of the first one.

If an update or a cancellation has the `orderVersion` attribute, its number must be greater than the current version of the purchase order. An older version is rejected.

## Troubleshoot purchase orders

The HTTP status of a response is always `200 OK`. Read the result from the `Status` element of the cXML document:

| cXML status | Cause |
| --- | --- |
| `200` | The purchase order is processed. |
| `400` | The purchase order does not match the requisition, the customer order cannot be changed, the end user is not found, or the currency is not available in the store. |
| `401` | The shared secret or sender domain is wrong, or the identity has no active mapping. |
| `450` | The type of the purchase order is not supported. |
| `500` | Another document of the same purchase order is being processed, punchout is off for the store, or another error occurred. The procurement system can send the request again later. |

<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../mapping-users-and-organizations">← Mapping users and organizations</a>
    <a href="../../push-messages/overview">Push messages module overview →</a>
</div>

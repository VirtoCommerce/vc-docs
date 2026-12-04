# ChangeOrderStatus  ==~mutation~==

This mutation changes the status of an order. The caller must be signed in.

Starting with XOrder 3.1020.0, the mutation checks the new status and the transition:

* The status must be a value of the `Order.Status` dictionary, matched exactly and case-sensitively. Custom statuses added to the dictionary are accepted. The same list is returned by the `orderStatuses` query.
* Administrators and users with the global `order:update` permission can set any status from the dictionary on orders they can access.
* Other users, such as buyers, can only change their own or their organization's order from `New` or `Pending` to `Cancelled`.
* Setting the status the order already has returns `true` and saves nothing.

A status outside the dictionary or a transition the caller is not allowed to make returns a `ValidationError`, and the order is not saved. An anonymous call returns `Unauthorized`.

!!! note
    A user whose `order:update` permission is limited to a store scope gets the same transitions as a buyer. To change this, override `CanChangeOrderStatusAuthorizationHandler.CanChangeAnyStatusAsync` in your solution. To allow more transitions for buyers, override `ChangeOrderStatusCommandHandler.IsStorefrontTransitionAllowed`.

## Arguments

The `InputChangeOrderStatusType!` represents the input object for changing the status of an order.

| Field                  | Description                                              |
|------------------------|----------------------------------------------------------|
| `orderId`  ==String==  | The Id of the order for which the status will be changed.|
| `status`  ==String==   | The new status to be assigned to the order. Must be a value of the `Order.Status` dictionary. |


## Possible returns

| Possible return       | Description                                          	|
|-----------------------|------------------------------------------------------	|
| `Boolean`           	|  `true` if the status was changed or already had this value. A status or transition that is not allowed returns a `ValidationError`.  	|


## Example

<div class="grid" markdown>

```graphql title="Mutation"
mutation changeOrderStatus ($command: InputChangeOrderStatusType!) {
changeOrderStatus (command: $command) }
```

```json title="Variables"
"command": {
"orderId":  "2be32440-ee84-4dd5-aa9b-fcbe35bf61f0",
"status":  "Cancelled"
}
```

</div>

This example cancels a `New` or `Pending` order, which a buyer is allowed to do.

<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../create-order-from-cart">← CreateOrderFromCart mutation</a>
    <a href="../process-order-payment">ProcessOrderPayment mutation →</a>
</div>

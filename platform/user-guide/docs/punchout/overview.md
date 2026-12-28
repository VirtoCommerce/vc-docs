# Overview

The **Punchout** module lets buyers open your store from their procurement system, such as Coupa, and return the selected items to it for approval. The module implements the cXML PunchOut protocol. After the approval, the procurement system sends the purchase order back, and the module creates a customer order.

[![Source code](media/source_code.png)](https://github.com/VirtoCommerce/vc-module-punchout)

[![Latest release](media/latest_release.png)](https://github.com/VirtoCommerce/vc-module-punchout/releases)

## Key features

With the Punchout module, you can:

* [Connect one or several procurement systems, each to its own store and with its own shared secret.](configuring-punchout.md)
* [Map a procurement system identity to one customer account or to a whole organization.](mapping-users-and-organizations.md)
* [Receive new purchase orders, order updates, and order cancellations.](managing-purchase-orders.md)

## How punchout works

A purchase goes through the following steps:

1. The buyer clicks your catalog in the procurement system. The system sends a cXML `PunchOutSetupRequest` to the Platform.
1. The Platform checks the request and returns the address of a start page. The buyer's browser opens it, and the buyer is signed in to the store without a password. The Frontend header shows the **Punchout mode** label.
1. The buyer adds products to the cart, selects the ones to send, and clicks **Create requisition**. In a punchout session, this button replaces **Place order**.
1. The selected items return to the procurement system with their prices. They are removed from the cart, and the items that were not selected stay there.
1. After the requisition is approved, the procurement system sends a cXML `OrderRequest`. The Platform creates a customer order with the prices that were sent to the buyer.

Each punchout session returns one requisition. To send more items, the buyer opens the store from the procurement system again.

!!! note
    The total of the requisition is the sum of its lines. Cart-level discounts, shipping, and taxes are not included.

## Versions

The features are available starting with the following versions:

| Feature | Punchout module | Frontend |
| --- | --- | --- |
| Punchout sessions, requisitions, new purchase orders, and user mapping. | 3.1000.0 | 2.61.0 |
| Organization mapping, order updates and cancellations, and purchase orders that combine several sessions. | 3.1001.0 | 2.61.0 |

Punchout 3.1000.0 and 3.1001.0 require Platform 3.1097.0 or higher. Punchout 3.1002.0 requires Platform 3.1113.0 or higher.

<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../../product-snapshot/enabling-products-snapshot">← Enabling products snapshot</a>
    <a href="../configuring-punchout">Configuring punchout →</a>
</div>

# Overview

In Virto Commerce Platform, Orders are managed via the **Order (Orders)** module and the **Order management** module representing a document-based flexible orders management system with possibility to add unlimited number of documents related to customer order. Install both modules to ensure full functionality and optimal performance in order management.

The **Order** module is designed to:

* Store order details.
* Manage orders created by users on client side. 
* Search for orders by keywords.

!!! info
    This module is not designed to be a full order processing system like ERP. It serves as storage for customer orders details and can be synchronized with different external processing systems.

The order itself contains minimum details.  You will find payment, shipment, and other order details on the documents.

[![Source code](media/source_code.png)](https://github.com/VirtoCommerce/vc-module-x-order)

[![Download](media/latest_release.png)](https://github.com/VirtoCommerce/vc-module-x-order/releases)


The **Order management** module is designed to:

* Add or remove line items from the order.
* Ensure accurate price calculations based on the Frontend Application logic, applying relevant discounts, store settings, and customer-specific pricing. 


[![Source code](media/source_code.png)](https://github.com/VirtoCommerce/vc-module-order-management)

[![Download](media/latest_release.png)](https://github.com/VirtoCommerce/vc-module-order-management/releases)



!!! note
    The order management process in Virto Commerce OMS is not coded and not pre-determined. This system is designed as an Order Details Editor with no validation logics available. The system is implied to be an additional storage for customer orders details.


[![video tutorial](media/video-tutorial-button.png)](https://youtu.be/qENWENyS0H0?si=jFpI5N7uNIn2U0LQ)

## Key features

The diagram below illustrates the interconnections among various key entities within the Orders module:

![Order key entities](media/key-entities.png){: style="display: block; margin: 0 auto;" }
<br>

With the Orders module, you can:

* [Manage shipment, payment, and refund documents](managing-documents.md)
* [Ship one order from several warehouses](shipping-from-several-warehouses.md)
* [Manage returns](managing-returns.md)
* [Send order information to Avalara](sending-order-information-to-avatax.md)
* [Track order changes](tracking-order-changes.md)

## Orders from every channel in one customer portal

Orders created through the Orders API, for example, from EDI or a customer service system, appear in the customer's order history on the Frontend. They are listed next to the orders placed online. Save each order with the customer's user and company, so that it appears in the right account.

!!! note
    The order history on the Frontend needs order indexing. [Set `Search:OrderFullTextSearchEnabled` to `true`](/platform/developer-guide/latest/GraphQL-Storefront-API-Reference-xAPI/getting-started) in the Platform configuration.


<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../../inventory/overview">← Inventory module overview</a>
    <a href="../main-objects">Order information →</a>
</div>

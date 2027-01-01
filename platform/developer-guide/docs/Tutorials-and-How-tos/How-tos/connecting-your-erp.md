# Connect Your ERP

You can connect your ERP, including a custom or in-house system, to Virto Commerce through its APIs, webhooks, and events. The connection can be direct or go through middleware. Partners have connected Virto Commerce to JD Edwards, Oracle ERP, and Agility (DMSi).

## Choose how to connect

There are two ways to connect:

* **Directly**: The ERP and Virto Commerce call each other's APIs. This suits one ERP and simple data flows. You build a custom module, or a script on the ERP side.
* **Through middleware**: Your integration layer, such as Azure Function Apps, Logic Apps, or MuleSoft, sits between them. This suits several systems, data that needs converting, or an ERP without a modern API.

## Plan data flows

The table below shows the usual direction for each type of data:

| Data | Usual direction | API | File import |
| --- | --- | --- | --- |
| Products | ERP or PIM to Virto Commerce | REST | CSV |
| Prices | ERP to Virto Commerce | REST, or [real-time lookup](real-time-erp-pricing.md) | CSV |
| Stock | ERP to Virto Commerce | REST | In the product CSV |
| Customers and organizations | Both ways | REST, GraphQL | CSV |
| Orders | Virto Commerce to ERP, with status updates coming back | REST | n/a |

## Match objects between systems

Products, categories, price lists, customers, organizations, and orders have an `OuterId` field. Store the ERP identifier there, so that both systems refer to the same object.

For products, categories, price lists, and orders, the REST API can also find an object by its `OuterId`. After the ERP accepts an order, write its ERP number back to the order.

## Send data to Virto Commerce

To load data from the ERP:

* **Sign in**: Give the ERP its own user with an [API key](/platform/user-guide/latest/security/api-key). Each call runs with that user's permissions.
* **Find the endpoints**: Open **/docs** on your Platform address to see the [REST API](swagger-api.md) of every installed module.
* **Save many objects at once**: Use the bulk endpoints for products, stock, and customers.
* **Change single fields**: Use [PATCH](update-using-patch.md), for example, to update an order status without sending the whole order.
* **Load large files**: Import products, prices, and customers from CSV. For other formats or a schedule, build an importer with the Data Import module.

## Send changes to ERP

To tell the ERP about changes in Virto Commerce, use:

* [Webhooks](../../Fundamentals/Event-Driven-Development/webhooks.md): Virto Commerce sends an HTTP request to your address when an order, product, price, stock level, or customer changes.
* [Event Bus](../../Fundamentals/Event-Driven-Development/event-bus.md): Virto Commerce publishes the same kinds of events to Azure Event Grid. Several systems can subscribe to them there, for example, [Azure Functions](connect-azure-function-to-events.md).

## Plan for these cases

Decide how your integration handles the following cases before you build it:

* **Data ownership**: Decide which system owns each type of data. Usually, the ERP owns prices and stock.
* **Failed deliveries**: Webhooks retry three times by default, then the error is saved in the log. For orders that must not be missed, send them from a background job, or compare both systems regularly.
* **Repeated deliveries**: A retried webhook can arrive twice. Use its `EventId` to skip events you have already processed.

![Readmore](media/readmore.png){: width="25"} [Integration failure handling](../../Operations/integration-failure-handling.md)


<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../real-time-erp-pricing">← Real-time ERP pricing</a>
    <a href="../integrate-a-crm">Integrating a CRM →</a>
</div>

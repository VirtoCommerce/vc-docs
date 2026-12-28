# Real-Time ERP Pricing

You can show each customer the price from your ERP or pricing engine. A custom module replaces the Virto Commerce price calculation with a call to your system. Every price that Virto Commerce calculates then comes from it: in the catalog, cart, checkout, and APIs.

## Choose real-time or scheduled prices

Prices can be requested from your system in real time or imported on a schedule:

| | Real-time prices | Scheduled import |
| --- | --- | --- |
| How it works | Virto Commerce asks your system each time it needs a price. | Your ERP loads prices into Virto Commerce price lists. |
| Use it when | Prices change often or depend on rules that exist only in the ERP. | Prices change on a known schedule, or the ERP cannot answer quickly enough. |
| What you build | A custom module. | An integration with the REST API, or a CSV import. |

## When prices are requested

With real-time prices, Virto Commerce calls your system in the following cases:

* **Catalog**: When a buyer opens a product or a product list. Products on the same page are requested together.
* **Cart**: Each time the cart is loaded. If a price has changed, the cart is updated and returns a warning with the new price.
* **Checkout**: When the order is created. The cart is loaded again, so its prices are requested once more.

## What your system receives

Each request carries the details needed to find the right price: product IDs, customer, organization, store, currency, and date.

To match Virto Commerce products and organizations with your ERP, store the ERP identifiers in their `OuterId` field.

## What your system returns

For each product, return:

* List price and currency.
* Sale price, if there is one.
* Minimum quantity, for volume prices. Return one price for each quantity break, and the cart applies the right one.

## Plan for these cases

Decide how your module handles the following cases before you build it:

* **Response time**: Pages wait for your system to answer. Request prices for several products in one call, and consider a short-lived cache in your module.
* **ERP unavailable**: Decide what buyers see. Your module can fall back to the prices stored in Virto Commerce price lists.
* **Product variations**: By default, a variation without its own price takes the price of its main product. If you replace the price calculation completely, return a price for every variation.
* **Search filters and sorting**: These use prices saved in the search index, so they can differ from a customer's live price.

## Next steps

To build the integration, see:

* [Extending Pricing module.](extending-pricing-module.md)
* [Connecting your ERP.](connecting-your-erp.md)
* [Price Export-Import.](/platform/user-guide/latest/price-export-import/overview)


<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../extending-pricing-module">← Extending Pricing module</a>
    <a href="../connecting-your-erp">Connecting your ERP →</a>
</div>

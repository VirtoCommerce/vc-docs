# Seasonal Catalogs and Digital Line Sheets

Publish a digital line sheet for each season: a set of products with their own prices and preorder dates, which selected customers and your sales reps can browse and order from.

## Collect the season's products

1. In your [virtual catalog](add-new-catalog.md#virtual-catalogs), create a category for the season, for example **Spring 2027**.
1. [Link products](managing-products.md#add-item-to-virtual-catalog) from your physical catalogs to this category. The products stay in their physical catalogs, so you don't create copies.

## Show the season to selected customers

[Assign user groups](../catalog-personalization/user-groups.md) to the season's category. With the default **DownTree** setting, its products get the same groups. Rebuild the search indexes for categories and products afterwards.

!!! note
    User groups apply to the product everywhere in the store, not only in the season's category. If a product had no user groups before, other customers no longer see it in its regular category either.

## Set prices for the season

In the [price list](../pricing/creating-new-price-list.md), fill in **Valid from** and **Valid till** for the season's prices.

## Allow preorders

For each product, open the **Fulfillment centers** widget, select a fulfillment center, turn on **Allow preorder** and enter the **Preorder availability date**. Customers can then order the product before it is in stock.

!!! note
    To show the date to customers, add it to your Frontend. It is available through the xAPI Catalog schema.

## Share a line sheet

Sales reps add the season's products to a list and [share it](/storefront/user-guide/latest/account/lists/#share-list):

* **Specific customers (for sales reps)**: The selected customers get a notification and add products from the list to their cart.
* **Anyone with link**: Anyone who has the link can view the list.

<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../setting-product-availability">← Managing product availability</a>
    <a href="../managing-properties">Managing properties →</a>
</div>

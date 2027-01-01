# Search by SKU and Part Number

Customers can type a product name, SKU, or part number into the Frontend search bar. By default, the search covers:

* Product name.
* SKU, including the SKUs of product variations.
* Manufacturer part number (MPN) and GTIN.
* Product and variation properties with the **Short text** or **Long text** [value type](managing-properties.md#value-type-selection).
* Product descriptions.
* SEO page title, meta description, and meta keywords.

## Add old part numbers and other names

To let customers find a product by a replaced part number, a supplier code, or another common name:

1. [Add a product property](managing-properties.md#configure-properties-for-catalog) with the **Short text** value type, for example, **Old part numbers**. Turn on **Multi-value** to store several numbers.
1. Open the product, click the **Properties** widget, and enter the values.
1. Click **OK**, then save the product.

A search for any of these values now finds the product.

!!! note
    Numbers saved with the **Decimal number** or **Integer** value type can be used in filters, but the search bar does not find them.

## Related settings

* To match scanned codes exactly, see [Configure Barcode Scanner Search](configuring-barcode-scanner-search.md).
* If your store already runs on Elastic App Search, see [Tune Search Relevance](../elastic-app-search/search-relevance-tuning.md) for synonyms and curations.

<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../configuring-barcode-scanner-search">← Configuring barcode scanner search</a>
    <a href="../managing-SEO">Managing SEO →</a>
</div>

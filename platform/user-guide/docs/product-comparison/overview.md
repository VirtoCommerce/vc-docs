# Overview

The **Product Comparison** module lets customers compare products side by side on the Frontend. It keeps each customer's compare list on the server, so the list is the same on every device and browser.

[![Source code](media/source_code.png)](https://github.com/VirtoCommerce/vc-module-product-comparison)

[![Latest release](media/latest_release.png)](https://github.com/VirtoCommerce/vc-module-product-comparison/releases)

## Key features

With the Product Comparison module:

* A signed-in customer has one compare list per store. A customer who works for several organizations has a separate list for each of them.
* Guests can compare products too. When a guest signs in, their list is merged into the account list.
* Products are grouped by category. You [set how many products](settings.md#store-settings) can be compared in one category.
* Configurable products are compared with the options the customer chose.
* Products deleted from the catalog leave the lists.
* A daily job [deletes outdated lists](settings.md#cleanup-settings).

The module includes the compare buttons, links, and page of the Frontend. A Frontend without the module has no product comparison.

![Readmore](media/readmore.png){: width="25"} [Comparing products on the Frontend](/storefront/user-guide/latest/shopping/compare-products)

<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../../price-export-import/importing-price-lists">← Importing price lists</a>
    <a href="../settings">Installing and configuring Product Comparison →</a>
</div>

# Overview

The **Inventory** module enables tracking the stock level and managing fulfillment centers.

This is not a WMS (Warehouse Management System): it tracks a stock quantity per fulfillment center, not bin locations, putaway, pick lists, wave picking, or cycle counts. For those, integrate a dedicated WMS against the fulfillment center as the shared location reference.

In the ecommerce sector, day-to-day inventory management helps increase business intelligence and visibility. eCommerce business owners have better ongoing control when they constantly keep an eye on their inventory.

[![Source code](media/source_code.png)](https://github.com/VirtoCommerce/vc-module-inventory)

[![Download](media/latest_release.png)](https://github.com/VirtoCommerce/vc-module-inventory/releases)

[![video tutorial](media/video-tutorial-button.png)](https://youtu.be/LAI1ejDnze8?si=lQia2WtwY1QuxoGs)

## Key features

The diagram below illustrates the Inventory module functionality:

![Inventory Logical Overview](media/key-entities.png){: style="display: block; margin: 0 auto;" }

With the Inventory module, you can:

* [Track inventory and stock](managing-inventory.md).
* [Manage fulfillment centers](managing-fulfillment-centers.md).
* [Manage product availability](../catalog/setting-product-availability.md).
* [Take stock for one order from several locations](which-location-fulfills-order.md).
* [Customize your inventory module](settings.md).

## Branch stock on Frontend

You can keep stock per branch. Buyers filter the catalog by availability at the branches they select. On the product page, they can check each pickup location: available today or after a transfer.

![Readmore](media/readmore.png){: width="25"} [Branch filter on the Frontend](/storefront/user-guide/latest/navigation/homepage-layout#catalog-items-details)



<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../../pricing/overview">← Pricing module overview</a>
    <a href="../managing-inventory">Managing inventory →</a>
</div>

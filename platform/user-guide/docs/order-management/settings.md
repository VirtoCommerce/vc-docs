# Settings

To manage the settings:

1. Click **Settings** in the main menu.
1. In the search field of the next blade, type **Orders** to find the settings related to the module.
1. Select:
    * [General settings.](#general-settings)
    * [Notification settings.](#notification-settings)
    * [Products settings.](#products-settings)
    * [Invoice settings.](#invoice-settings)
    * [Template settings.](#template-settings)

## General settings

In the general settings blade, you can find both global and store-specific settings and configure order, shipment, and payment statuses, enable order changes logging or event-based indexing and more:

![Order general settings](media/order-general-settings.png){: style="display: block; margin: 0 auto;" }

## Notification settings

In the **Notification** blade, you can configure notifications sent to the users:

![Notification settings](media/notification-settings.png){: style="display: block; margin: 0 auto;" }

## Products settings

In the **Products** blade, you can configure the following settings:

![Product settings](media/product-settings.png){: style="display: block; margin: 0 auto;" }

### Purchased before filter

The **Purchased before store filter** setting enables or disables corresponding filter on the frontend:

![Purchased before](media/filter-by-purchased-before-status.gif){: style="display: block; margin: 0 auto;" }

This setting activates the logic to enrich the product index with customer purchase history. It also extends the product index schema with a new field: `__purchase_by_user_<StoreId>`, containing user IDs of customers who have previously purchased the product:

![Index](media/purchased-before-index.png){: style="display: block; margin: 0 auto;" }

[Rebuild the product index](../catalog/product-indexing.md) to populate the `__purchase_by_user_<StoreId>` fields with historical data.

To update the index with the corresponding user IDs upon new order creation, [trigger an update via the event](#products-settings) after the order has been successfully created.

### Low stock threshold

The **Low stock threshold for purchased products (xAPI)** setting is available in the settings of a store. Products with this stock or less appear under **Low stock** in the **Items** view of the customer's [orders page](/storefront/user-guide/latest/account/orders). The default is 50.

The setting requires the xOrder module 3.1022.0 or higher and Frontend 2.66.0 or higher.

## Invoice settings

The **Allow external resources in invoice PDF** setting is available with Order module 3.1030.0 and higher. It defines whether the [invoice PDF](managing-documents.md#get-invoice-pdf) can load images, styles, and fonts from public addresses:

* **Off** (default): External resources are not loaded. The PDF is still created, without them.
* **On**: The PDF loads external resources from public addresses on ports 80 and 443. JavaScript stays blocked.

If you customized the invoice template and it links to images, [embed the images in the template](../notifications/notification-templates.md#images-in-invoice-pdf-template) after you update the module. We recommend this option because it works with the default setting.

!!! note
    On Windows, images from `https` addresses do not appear in the PDF even when the setting is on. Embed them in the template.

## Template settings

To open store-specific template settings:

1. Open **Stores** from the main menu.
1. In the next blade, select  your store.
1. In the next blade, click the **Settings** widget.
1. Find **Order** settings in the left panel and configure the following:

    ![Template settings](media/order-templates.png){: style="display: block; margin: 0 auto;" }

1. Click **Save** in the toolbar to save the changes.

Your modifications have been applied.

<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../order-price-restriction">← Restrict order prices</a>
    <a href="../../contacts/overview">Contacts module overview →</a>
</div>
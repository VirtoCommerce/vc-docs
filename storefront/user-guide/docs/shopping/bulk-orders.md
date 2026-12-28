# Bulk Orders

The **Bulk orders** function allows users to place orders for a large quantity of products or multiple items at once. 

Click **Bulk order** on the top menu:

![bulk order](../media/bulk-order.png)

The **Bulk order** pad opens. You will see the following placement options:

* From file.
* By copy-pasting.
* Manually.

![Bulk order options](../media/bulk-order-options.png){: style="display: block; margin: 0 auto;" width="550"}


=== "From file"

    Intelligent document processing allows you to upload printed or handwritten files containing order details. It not only recognizes and extracts text from documents, but also understands the context and meaning of the information. To place your bulk order from file:

    1. In the **Bulk order** pad, click the **From file** tab.
    1. Drag and drop or browse your file containing order details.

    In a few seconds, the file will be properly recognized, the products will be found in the catalog, and their correct quantities will be added to the order:

    ![AI doc recognition](../media/handwriting-recognition.gif)

=== "Copy and paste"

    To copy and paste your order details:

    1. In the **Bulk order** pad, click the **Copy & paste** tab.
    1. Copy and paste item records from your CSV file into the field using the following format: **SKU,Quantity**. Each record should start with a new line:

    ![Copy and paste](../media/copy-paste.png)

    !!! note
        Similar product SKUs might belong to different products from different catalogs. If duplicate SKUs are detected, you will receive a notification and be prompted to select the intended product from a dropdown list.
        ![Similar SKUs](../media/duplicated-skus.png){: width="600"}

=== "Manually"

    1. In the **Bulk order pad**, click the **Manually** tab:
    1. Enter SKUs and quantities of the items you want to order:

    ![pad](../media/bulk-order-pad.png)

    !!! note
        Similar product SKUs might belong to different products from different catalogs. If duplicate SKUs are detected, you will receive a notification and be prompted to select the intended product from a dropdown list.
        ![Similar SKUs](../media/duplicated-skus.png){: width="600"}

Now you can [add products to cart](products-purchase-options.md) or [request a quote](submit-quotes.md).

## Order from bill of materials

You can use the **Bulk order** pad to order every component of a bill of materials at once:

1. Upload the bill of materials in the **From file** tab, or paste its SKUs and quantities in the **Copy & paste** tab.
1. Add all the components to the cart.
1. Check out or request a quote from the cart.

<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../back-in-stock-notifications">← Back-in-stock notifications</a>
    <a href="../compare-products">Product comparison →</a>
</div>

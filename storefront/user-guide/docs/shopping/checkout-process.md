# Checkout

Checkout is the final stage of the online shopping process where customers provide payment and shipping information, review their order, and confirm the purchase. 

To complete your order:

1. Click **Cart** in the top menu to open the cart details:

    ![Cart](../media/cart-top-menu.png)

    Here you can:
    
    * View the items you have ordered grouped by vendor.
    * Change the quantity of items ordered.
    * Delete items in bulk or individually.
    * Check the items to order now, in bulk or individually. Unchecked items stay in the cart for a later order.
    * Request for a quote.
    * Clear the cart.
    * View the gifts you can receive as part of a loyalty program. The gifts appear automatically and are preselected.
    * Apply a promotion code.
    * Proceed to checkout.

    ![Cart details](../media/cart-details.png)

    The cart page may also show recently browsed products if this [feature is enabled](/platform/user-guide/latest/recommend/enable-recommendations). This reflects the shopper's own browsing history rather than cross-sell or upsell suggestions. For those, see [Dynamic associations](/platform/user-guide/latest/dynamic-associations/overview).

    ![Recently browsed products](../media/recently-browsed-products.png){: width="850"}


1. Click **Proceed to checkout**.

    !!! note
        The checkout process for carts containing only digital products does not include the **Shipping** step since digital products do not require shipping.

1. Select a delivery option:

    === "Pickup"

        Select a pickup point from the list if you do not require delivery and provide your comments, if any.
        <br>
        <br>
        ![Readmore](../media/readmore.png){: width="25"} [Managing pickup locations](/platform/user-guide/latest/shipping/managing-shipping-methods#add-or-edit-pickup-location)
        <br>
        <br>

        <div>
        <script async src="https://js.storylane.io/js/v2/storylane.js"></script>
        <div class="sl-embed" style="position:relative;padding-bottom:calc(49.22% + 25px);width:100%;height:0;transform:scale(1)">
            <iframe loading="lazy" class="sl-demo" src="https://virtocommerce.storylane.io/demo/jkbt5xziclvk?embed=inline" name="sl-embed" allow="fullscreen" allowfullscreen style="position:absolute;top:0;left:0;width:100%!important;height:100%!important;border:1px solid rgba(63,95,172,0.35);box-shadow: 0px 0px 18px rgba(26, 19, 72, 0.15);border-radius:10px;box-sizing:border-box;"></iframe>
        </div>
        </div>

    === "Shipping"

        * Select a shipping address if you need you order to be delivered to your address.

            !!! note
                If [Shipping address policy](/platform/user-guide/latest/store/settings#general-settings) is enabled in the Platform, the shipping address on the Shipping page will be prefilled with the most recently used address.

        * Select a delivery method from the dropdown list: **Ground** or **Air**. The shipping cost appears in the order summary.
        * Enter your comments, if any.

        <div>
        <script async src="https://js.storylane.io/js/v2/storylane.js"></script>
        <div class="sl-embed" style="position:relative;padding-bottom:calc(49.22% + 25px);width:100%;height:0;transform:scale(1)">
            <iframe loading="lazy" class="sl-demo" src="https://virtocommerce.storylane.io/demo/u9ij2ezv6nkh?embed=inline" name="sl-embed" allow="fullscreen" allowfullscreen style="position:absolute;top:0;left:0;width:100%!important;height:100%!important;border:1px solid rgba(63,95,172,0.35);box-shadow: 0px 0px 18px rgba(26, 19, 72, 0.15);border-radius:10px;box-sizing:border-box;"></iframe>
        </div>
        </div>

1. Click **Proceed to billing** to proceed to the next step.

1. Specify payment details:
    * Select a billing address from the list, add new one, or check **Same as shipping address**. 
    * Select a payment method from the dropdown list:

        === "Bank card (Authorize.Net)"
        
            **Authorize.net** adds the **Payment** step to the checkout process. It does not appear if you choose to pay manually.

        === "Bank card (Skyflow)" 
        
            **SkyFlow** adds the **Payment** step to the checkout process. It does not appear if you choose to pay manually. It allows you to save credit cards for further payments and select previously saved cards from the dropdown list.

        === "Bank card (CyberSource)"

            **CyberSource**  adds the **Payment** step to the checkout process. It does not appear if you choose to pay manually. It allows you to save credit cards for further payments and select previously saved cards from the dropdown list.

        === "Manual"
        
            **Manual payment** allows you to pay for the order later.

        === "Pay with points"

            **Pay with points** allows you to pay for the order with loyalty points earned from previous activity.

    * Enter your purchase order number, if the field is enabled for your store. The number is saved with the order.

    !!! note
        For **Authorize.net** and **Skyflow**, the credit card form is shown directly on the checkout page as soon as you select the payment method, so you can enter your card details on the same page.

<br>
<br>
    ![Billing step](../media/billing-step.png){: style="display: block; margin: 0 auto;" }

!!! note
    The names of payment methods can be localized:

    ![Localized payment methods](../media/localized-payment-methods.png){: style="display: block; margin: 0 auto;" width="350"}

1. Click **Review order** to review your order details. You can not edit your information here, but you can return to any of the previous steps by clicking them in the navigation path menu:
<br>
<br>
    ![Path](../media/navigation-path-menu.png){: style="display: block; margin: 0 auto;" width="400"}
<br>
<br>
    This step activates the **Print order** button:
<br>
<br>
    ![Print order](../media/print-order.png){: style="display: block; margin: 0 auto;" width="700"}

1. Click **Place order**. Depending on your choice in step 5, you will either be notified that the order has been successfully placed (manual payment. Last step of this instruction) or you will be offered to pay for the order (bank card payment). Fill in the bank card details, then click **Pay now**. 

    !!! note 
        In case of the Skyflow or CyberSource option, you can save card for future payments, and then select a previously saved card from the dropdown list. You can view your saved cards at **Account --> Saved credit cards**.

        ![Readmore](../media/readmore.png){: width="25"} [Saved credit cards](../account/saved-credit-cards.md) 

    ![payment](../media/payment-step.png)

1. Your order has been successfully placed:

    ![Notification](../media/order-completed-notification.png){: style="display: block; margin: 0 auto;" width="400"}

You can view your orders at **Account --> Orders**.
<br>
<br>
![Readmore](../media/readmore.png){: width="25"} [Viewing orders](../account/orders.md)

<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../notifications">← Notifications</a>
</div>

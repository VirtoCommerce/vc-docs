# xOrder

The **xOrder** module provides high performance API for order data with the following key features:

* Getting and searching orders.
* Basic order workflow operations.

| Queries                                     	| Objects                                                                                   | Mutations                               	|
|--------------------------------------------	|-----------------------------------------------------------------------------------------	|-------------------------------------------|
| [Order](queries/order.md)<br> [Orders](queries/orders.md)<br> [OrganizationOrders](queries/organization-orders.md) <br>[OrderStatuses](queries/orderStatuses.md) <br> [shipmentStatuses](queries/shipmentStatuses.md) <br> [paymentStatuses](queries/paymentStatuses.md)<br> [orderLineItemStatuses](queries/orderLineItemStatuses.md)<br> [purchasedProducts](queries/purchasedProducts.md)<br> [organizationPurchasedProducts](queries/organizationPurchasedProducts.md)| [CustomerOrderType](objects/customer-order-type.md)<br> [OrderAddressType](objects/order-address-type.md)<br> [OrderLineItemType](objects/order-line-item-type.md)<br> [PaymentInType](objects/payment-in-type.md)<br> [InputOrderPaymentType](objects/input-order-payment-type.md)<br> [AuthorizePaymentResultType](objects/authorize-payment-result-type.md)<br> [InitializePaymentResultType](objects/initialize-payment-result-type.md)<br> [ProcessPaymentRequestResultType](objects/process-payment-request-result-type.md)<br> [InputOrderBankCardInfoType](objects/input-order-bank-card-info-type.md)<br>[OrderShipmentType](objects/order-shipment-type.md)<br> [OrderShippingMethodType](objects/order-shipping-method-type.md)<br> [OrderShipmentItemType](objects/order-shipment-item-type.md)<br> [OrderShipmentPackageType](objects/order-shipment-package-type.md)<br> [InputOrderAddressType](objects/input-order-address-type.md)<br> [OrderTaxDetailType](objects/order-tax-detail-type.md)<br> [OrderDiscountType](objects/order-discount-type.md)<br> [OrderPaymentMethodType](objects/order-payment-method-type.md)<br> [CustomerOrderConnection](objects/customer-order-connection.md)<br> [CustomerOrderEdge](objects/customer-order-edge.md)<br> [PaymentTransactionType](objects/payment-transaction-type.md)<br> [CurrencyType](objects/payment-transaction-type.md)<br> [KeyValuetype](objects/key-value-type.md)<br> [InputKeyValuetype](objects/input-key-value-type.md)<br> [FilterFacet](objects/filter-facet.md)<br>[RangeFacet](objects/range-facet.md)<br>[TermFacet](objects/term-facet.md)<br>[FacetTermType](objects/facet-term-type.md)<br>[FacetRangeType](objects/facet-range-type.md)<br> [PurchasedProductConnection](objects/PurchasedProductConnection.md)<br> [PurchasedProduct](objects/PurchasedProduct.md)<br> [PurchasedProductOrder](objects/PurchasedProductOrder.md)<br> [PurchasedProductQuickFilter](objects/PurchasedProductQuickFilter.md)<br>| [ChangePurchaseOrderNumber](mutations/change-purchase-order-number.md)<br> [CreateOrderFromCart](mutations/create-order-from-cart.md)<br> [ChangeOrderStatus](mutations/change-order-status.md)<br> [ProcessOrderPayment](mutations/process-order-payment.md)<br> [UpdateOrderDynamicProperties](mutations/update-order-dynamic-properties.md)<br> [UpdateOrderItemDynamicProperties](mutations/update-order-item-dynamic-properties.md)<br> [UpdateOrderShipmentDynamicProperties](mutations/update-order-shipment-dynamic-properties.md)<br> [UpdateOrderPaymentDynamicProperties](mutations/update-order-payment-dynamic-properties.md)<br>[InitializePayment](mutations/initialize-payment.md)<br> [AuthorizePayment](mutations/authorize-payment.md)<br>[AddOrUpdateOrderPayment](mutations/add-or-update-order-payment.md)	|


[![Source code](media/source_code.png)](https://github.com/VirtoCommerce/vc-module-x-order/releases)

[![Latest release](media/latest_release.png)](https://github.com/VirtoCommerce/vc-module-x-order/releases/latest)

<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../../News/overview">← News module overview</a>
    <a href="../queries/order">Order query →</a>
</div>

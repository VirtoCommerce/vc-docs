# UCP Web API

The module exposes the following UCP endpoints. Agents that use MCP call the same operations as [tools](mcp-server.md#tools).

## Authentication

A request without a bearer token is anonymous. To act for a buyer, send an OAuth access token issued for the MCP resource of UCP, `https://store.example.com/ucp/mcp`. The client gets it in the same way as an [MCP client](authenticated-buyer-setup.md).

Starting with UCP 3.1011.0, the token must meet the rules of the MCP endpoint:

* A token that is expired, revoked, issued for another address, or issued without a user gets `401 invalid_token`. The request is not served as anonymous.
* A back-office cookie, an API key, and basic authentication are ignored, and the request is anonymous.
* The `X-Buyer-User-Id` and `X-Buyer-Organization-Id` headers are refused with `403 buyer_context_mismatch`.

The token rules do not apply to `POST /ucp/v1/internal/handoff/restore`. The Frontend calls it with its own sign-in of the buyer, and the module checks that the checkout link belongs to this buyer.

## Discovery

The discovery endpoint returns the UCP profile:

```http
GET /.well-known/ucp
```

The profile follows the UCP standard, version `2026-08-25`. It contains the `dev.ucp.shopping` and `com.virtocommerce.ucp` services, both with the address of the MCP endpoint, and the standard capabilities. Clients can cache it for five minutes and revalidate it with `ETag`.

The full store profile is returned by the `get_store_capabilities` [tool](mcp-server.md#tools). It contains the default store, endpoints, authentication, guidance for agents, payment handlers, and error codes.

## Catalog search

The catalog search endpoint returns products for a store:

```http
POST /ucp/v1/catalog/search
```

Example request:

```json
{
  "query": "iphone",
  "context": {
    "store_id": "store-acme",
    "currency": "USD",
    "language": "en-US"
  },
  "filters": {
    "price": {
      "min": 50000,
      "max": 100000
    }
  },
  "pagination": {
    "limit": 10
  }
}
```

UCP prices and price filters use minor units. For example, `$700.00` is represented as `70000`. Catalog and cart amounts always use two decimal digits. Order amounts use the decimal digits of the currency in UCP 3.1013.0 and higher.

## Product detail

The product detail endpoint returns a single product:

```http
GET /ucp/v1/catalog/products/{id}?store_id=store-acme&currency=USD&culture_name=en-US
```

The product response includes id, code, name, slug, image URL, brand, product type, price, list price, availability, attributes, and variations. If a product is not found, the endpoint returns the structured error `product_not_found`.

## Cart assembly

The cart assembly endpoints create and manage buyer carts:

```http
POST /ucp/v1/carts
GET /ucp/v1/carts?store_id=store-acme&currency=USD&culture_name=en-US&buyer_id={buyerId}
GET /ucp/v1/carts/{cartId}?store_id=store-acme&currency=USD&culture_name=en-US
PUT /ucp/v1/carts/{cartId}
PATCH /ucp/v1/carts/{cartId}
```

`create_cart` creates a cart through the xCart `addItem` mutation, then applies coupons through `addCoupon`.

`list_carts` is a Virto extension over the xCart `carts` query. An anonymous buyer must pass the `buyer_id` returned by `create_cart`. For a signed-in buyer, the buyer and organization come from the token. The endpoint never returns the carts of all buyers.

`GET /ucp/v1/carts/{cartId}` works only for signed-in buyers, because it does not accept `buyer_id`. An anonymous request gets `invalid_request`. To read an anonymous cart, use `GET /ucp/v1/carts` with `buyer_id` or the `get_cart` tool.

For a signed-in buyer, `create_cart` adds items to the existing default cart of the buyer.

`PUT` and `PATCH` both run `update_cart`, which follows UCP replacement semantics. The request describes the desired final cart state, and the adapter computes the required xCart mutations:

- `addItem`
- `changeCartItemQuantity`
- `removeCartItem`
- `addCoupon`
- `removeCoupon`

To remove a line item, omit it from `line_items` or pass an existing `line_items[].id` with `quantity: 0`.

## Geography

The geography endpoints resolve countries and regions:

```http
GET /ucp/v1/geography/countries?query=United%20States&limit=10
GET /ucp/v1/geography/countries/resolve?query=KZ
GET /ucp/v1/geography/countries/{countryId}/regions
```

Geography endpoints are thin adapters over the platform `ICountriesService`:

- `list_countries` returns platform countries and supports simple search by `id` or `name`.
- `resolve_country` accepts ISO2, ISO3, or platform country name and returns the platform country id, for example `KZ -> KAZ`.
- `list_regions` returns platform regions or provinces for a resolved country id.
- `city` is not resolved through a dictionary and remains a free-text checkout address field.

MCP clients should use these endpoints before checkout when country or region data comes from natural language input. This avoids guessing and preserves the existing Frontend and xCart address contracts.

## Checkout handoff

The checkout handoff endpoints prepare a checkout and hand off to the hosted Frontend:

```http
POST /ucp/v1/checkouts
PATCH /ucp/v1/checkouts/{checkoutId}
GET /ucp/v1/checkouts/{checkoutId}/payment-handlers
POST /ucp/v1/checkouts/{checkoutId}/handoff
POST /ucp/v1/internal/handoff/restore
```

The current checkout flow is hosted-only:

- `create_checkout` creates a checkout snapshot from the cart.
- If the request contains `shipping_address` or `billing_address`, the module applies them to xCart before creating the snapshot.
- `update_checkout` updates address hints before payment and applies addresses to xCart.
- `checkout_and_handoff` creates the checkout snapshot and immediately returns the hosted checkout `continue_url`. MCP clients should prefer it when the buyer is ready to pay or continue to Frontend checkout.
- `handoff_checkout` returns a `continue_url` with an opaque `ucp_session`.
- `POST /ucp/v1/internal/handoff/restore` is called by the Frontend. It validates `ucp_session` and returns the cart and checkout context. See [Handoff restore](mcp-server.md#handoff-restore).
- Shipping method and payment details are completed in Frontend checkout.

`ucp_session` is an opaque random token. The checkout context is stored on the server until the link is used or its [lifetime](configuration.md#store-settings) ends. If the Platform runs on several instances, [configure Redis](configuration.md#checkout-links-on-several-instances).

`shipping_address` and `billing_address` are applied to the cart through the xCart `addOrUpdateCartAddress` mutation and are also stored in the temporary handoff session payload. Before writing an address, UCP normalizes `country_code` through the platform `ICountriesService`. If the selected country has regions, `region` and `region_id` are normalized through `GetCountryRegionsAsync`.

An address needs `first_name` and `last_name`, and `shipping_address` also needs `postal_code`. Otherwise, the module returns `invalid_request`. Pass `email` and `phone` as well, if they are available.

If the `UCP.StoreManagedAddresses` [store setting](configuration.md#store-settings) is on, the addresses in the request are ignored.

`notes` are not treated as a delivery address. If the request contains an address only in `notes`, the response includes the warning `shipping_address_not_notes`. The next `update_checkout` or `handoff_checkout` call should include a structured `shipping_address`.

Example handoff request:

```json
{
  "cart_id": "cart-1",
  "context": {
    "store_id": "store-acme",
    "currency": "USD",
    "language": "en-US",
    "buyer_id": "ucp-anonymous-0123456789abcdef0123456789abcdef"
  },
  "buyer": {
    "email": "buyer@example.com"
  },
  "shipping_address": {
    "first_name": "Ada",
    "last_name": "Buyer",
    "line1": "1 Main St",
    "city": "Seattle",
    "region_id": "WA",
    "region": "Washington",
    "postal_code": "98101",
    "country_code": "US",
    "country_name": "United States",
    "phone": "555-0100",
    "email": "buyer@example.com"
  },
  "billing_address": {
    "first_name": "Ada",
    "last_name": "Buyer",
    "line1": "1 Main St",
    "city": "Seattle",
    "region_id": "WA",
    "region": "Washington",
    "postal_code": "98101",
    "country_code": "US",
    "country_name": "United States",
    "phone": "555-0100",
    "email": "buyer@example.com"
  },
  "payment_handler": "hosted_checkout"
}
```

## Order tracking

The order tracking endpoints return order status after handoff:

```http
GET /ucp/v1/orders/{orderId}?buyer_id={buyerId}&culture_name=en-US
GET /ucp/v1/orders?cart_id={cartId}&placed_after={issuedAt}&buyer_id={buyerId}&culture_name=en-US
GET /ucp/v1/orders?order_number={orderNumber}&buyer_id={buyerId}
```

`track_order` returns order status, order number, totals, line items, shipment snapshot, payment snapshot, and shipment tracking fields when they are available in order data.

After hosted handoff, the client usually does not know `order_id` yet. Look the order up by the original `cart_id` and pass the `issued_at` value of the handoff as `placed_after`. The cart keeps its ID after an order is placed, so without `placed_after` only the newest order of the cart and its child orders are returned. In the response, `order` is the newest top-level order, and `orders` lists all orders found, including child orders.

`placed_after` is an ISO 8601 timestamp. Encode it in the URL, because an unencoded `+` in the offset causes `400`.

Orders are searched only within the buyer and organization of the request. If a buyer signs in during guest checkout, link this buyer before tracking the order. If the order is not found or not created yet, the endpoint returns `order_not_found`.

## Order list

UCP 3.1013.0 and higher returns the orders of the signed-in buyer in the store, newest first:

```http
GET /ucp/v1/orders/list?unpaid_only=true&limit=10
GET /ucp/v1/orders/list?status=New&status=Processing&placed_after=2026-01-01T00:00:00Z&cursor={cursor}
```

The list contains only the orders of the buyer within the organization from the token. An anonymous request gets `identity_required`.

| Parameter | Description |
| --- | --- |
| `status` | Order status. Repeat the parameter for several statuses. In the `list_orders` tool, use the `statuses` array. |
| `placed_after`, `placed_before` | The period when the orders were created. |
| `unpaid_only` | Only orders with an amount due. |
| `paid_only` | Only fully paid orders. Cannot be combined with `unpaid_only`. |
| `limit`, `cursor` | Page size and the `pagination.cursor` value of the previous page. The [store settings](configuration.md#store-settings) define the default and the largest page. |

Each order has `totals.paid_total` and `totals.amount_due`. `unpaid_only` and `paid_only` are applied after the search, so `pagination.total_count` counts the orders before this filter.

## Error model

The module returns the following known UCP error codes:

| Code | HTTP status | Description |
| --- | --- | --- |
| `invalid_request` | `400` | A required value is missing or invalid. An unknown country gets `404`. |
| `missing_store_id` | `400` | The store is not found by the host and is not passed in the request. |
| `identity_required` | `401` | The operation needs a signed-in buyer, or the token is refused. |
| `buyer_context_mismatch` | `403` | The buyer or organization in the request does not match the token, the cart, or the checkout link. |
| `product_not_found`, `cart_not_found`, `order_not_found` | `404` | The object does not exist. An order of another buyer also gets `order_not_found`. |
| `out_of_stock`, `insufficient_stock`, `inventory_unavailable` | `409` | xCart refused the quantity. |
| `handoff_in_progress` | `409` | Another request is restoring the same checkout link. Repeat the request. |
| `xapi_invalid_response` | `500` | xAPI returned an invalid response. |

GraphQL errors of xAPI are not converted. The REST API returns the original GraphQL response with the HTTP status `200`, so check the response for `errors`.

An error includes `correlation_id`: the value of the `X-Correlation-Id` header or the identifier of the request. The `X-Trace-Id` response header contains the ID of the [OpenTelemetry trace](configuration.md#observability).


<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../authenticated-buyer-setup">← Signing in buyers</a>
    <a href="../mcp-server">MCP server →</a>
</div>

# UCP MCP Server

Shopping agents connect to the `ucp` scope of the [MCP module](../MCP/overview.md#scopes):

```http
POST https://store.example.com/ucp/mcp
```

The MCP module serves the endpoint, checks tokens, and audits every call. The UCP module registers the scope and its tools. The endpoint is stateless, so requests can go to any instance of the Platform.

The tools do not accept Frontend URLs. The endpoint represents the store: the [host of the request](configuration.md#store-of-request) defines it. To work with another store of the same Platform, pass `store_id`. If no store is found, the call fails with `missing_store_id`.

## Tools

UCP 3.1013.0 provides 26 tools:

| Area | Tools |
| --- | --- |
| Discovery | `get_store_capabilities` |
| Catalog | `search_products`, `get_product` |
| Cart | `create_cart`, `list_carts`, `get_cart`, `update_cart` |
| Checkout | `create_checkout`, `update_checkout`, `get_payment_handlers`, `handoff_checkout`, `checkout_and_handoff` |
| Orders | `track_order`, `list_orders` (UCP 3.1013.0 and higher) |
| Geography | `list_countries`, `resolve_country`, `list_regions` |
| Buyer identity | `link_buyer_identity`, `logout_buyer` |
| UCP standard | `search_catalog`, `lookup_catalog`, `cancel_cart`, `get_checkout`, `complete_checkout`, `cancel_checkout`, `get_order` |

An administrator can [switch off](/platform/user-guide/latest/mcp/connected-agents/#switch-tools-off) any of them.

### UCP standard tools

Starting with UCP 3.1011.0, the endpoint also supports the shopping service of the UCP standard, `dev.ucp.shopping`, version `2026-08-25`. The tools in the last row of the table exist only in the standard. `get_product`, `create_cart`, `get_cart`, `update_cart`, `create_checkout`, and `update_checkout` accept both the arguments of the module and the standard ones. A call with `meta`, `catalog`, `cart`, or `checkout`, or with `id` instead of `cart_id` or `checkout_id`, gets the standard response.

The standard is supported with the following limitations:

* `complete_checkout` does not take payment. It returns the `requires_escalation` status and `continue_url`, where the buyer pays and places the order.
* `cancel_checkout` always returns an error. A checkout link expires by itself.
* `cancel_cart` empties the cart of an anonymous buyer. For a signed-in buyer, it returns an error.
* The agent profile in `meta` and the `idempotency-key` are accepted but not used.

## Anonymous and signed-in buyers

An agent can call the tools without a token. `create_cart` then creates a buyer ID in the `ucp-anonymous-<32 hex>` format. Pass this `buyer_id` in later calls to continue with the same cart. An anonymous request with any other `buyer_id` is refused with `buyer_context_mismatch`.

To act for a signed-in buyer, the agent calls `link_buyer_identity`:

* Without a token, the call gets `401`, and the agent starts the [sign-in](authenticated-buyer-setup.md).
* With a valid token, it returns `buyer_id`, `organization_id`, and the names of the buyer and organization. The email is returned only if the buyer allowed the **email** scope.

The buyer and the organization come only from the token. If a call passes other values, it is refused with `403 buyer_context_mismatch`. The `X-Buyer-User-Id` and `X-Buyer-Organization-Id` headers are refused too.

To move an anonymous cart to the account, the agent calls `update_cart` after the sign-in with the anonymous `buyer_id`, the `cart_id`, and all lines the cart must have. The anonymous cart is merged into the cart of the account, and lines that are not listed are removed. To keep the products already in the account cart, read it with `list_carts` first and include its lines. `list_orders` works only for signed-in buyers.

If the store does not allow anonymous users, or `UCP:AnonymousCatalog` is `false`, the endpoint asks for the sign-in from the first request.

!!! warning
    `UCP:AnonymousCatalog` makes MCP clients ask for the sign-in early. It does not protect the catalog: the REST API and a store named in `store_id` are not covered.

`logout_buyer` revokes the sign-in of the agent. This also signs out other connections that share it. It does not cancel the checkout links created before.

## Checkout envelopes

`create_checkout`, `handoff_checkout`, and `checkout_and_handoff` each return `continue_url` at a different place in the response. The table applies to calls with the arguments of the module, not to standard calls.

| Tool | Envelope | `continue_url` path |
| --- | --- | --- |
| `create_checkout` | `{ ucp, checkout, messages }` | No checkout link. `checkout.cart.continue_url` opens the cart page. |
| `handoff_checkout` | `{ result, last_checkout, next_step_after_payment }` | `result.checkout.continue_url` |
| `checkout_and_handoff` | `{ ok, cart_id, buyer_id, checkout, handoff, continue_url, next_step_after_payment }` | `continue_url` (top level) and `handoff.checkout.continue_url` (both present, equal) |

`checkout.id` equals `cart_id`. `create_checkout`'s snapshot total lives at `checkout.cart.totals.total.amount`; the `checkout` object itself carries no top-level `total` or `totals` field.

`checkout_and_handoff` requires `shipping_address` with `first_name`, `last_name`, and `postal_code` if the cart has no address yet. This does not apply if the store [assigns the addresses itself](configuration.md#store-settings). For an anonymous cart, pass `buyer_id` as well.

The link follows `endpoints.handoff_url_template` from `get_store_capabilities`. `issued_at` and `expires_at` show the lifetime of the link, which is defined by the `UCP.CheckoutLinkLifetimeMinutes` [store setting](configuration.md#store-settings). Pass `issued_at` to `track_order` as `placed_after` to find the orders of this checkout.

## Handoff restore

When the buyer opens `continue_url`, the Frontend restores the checkout. A link works once. If the restore answers `401`, the Frontend repeats it with the sign-in of the buyer.

| Condition | Response |
| --- | --- |
| The link is valid, and the buyer matches. | `200` with the cart and checkout. |
| The link was used, expired, or is unknown. | `400 invalid_request`: "ucp_session is invalid or expired." |
| The link of a signed-in buyer is opened without a sign-in. | `401 identity_required` |
| The link belongs to another buyer or organization. | `403 buyer_context_mismatch` |
| Another request is restoring the same link. | `409 handoff_in_progress`. The link stays valid, and the request can be repeated. |
| The cart has inventory errors. | `409` with the [inventory error](web-api.md#error-model). |

The response does not show whether an invalid link was used, expired, or never existed.

## Errors

A failed call returns `isError: true` with the error in the structured content:

```json title="create_cart with an empty line item"
{
  "is_error": true,
  "code": "invalid_request",
  "status_code": 400,
  "message": "line_items[].product_id is required.",
  "details": {}
}
```

The result of a shopping tool also contains the trace ID, if the call is traced. Use it to find the call in the audit log. GraphQL errors of xAPI are returned in their original form.

![Read more](media/readmore.png){: width="20"} [Error codes](web-api.md#error-model)


<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../web-api">← Web API</a>
    <a href="../upgrading">Upgrading →</a>
</div>

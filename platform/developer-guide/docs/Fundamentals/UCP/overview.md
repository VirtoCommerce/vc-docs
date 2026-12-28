# Virto Commerce UCP Module (Preview)

The Virto Commerce **UCP** module exposes HTTP APIs for Universal Commerce Protocol (UCP) on top of existing Virto Commerce Platform capabilities.

The module has two entry points:

* The REST API: discovery at `/.well-known/ucp`, and catalog, cart, checkout handoff, geography, and orders at `/ucp/v1/*`.
* The MCP endpoint for shopping agents at `/ucp/mcp`. Starting with UCP 3.1011.0, the [MCP module](../MCP/overview.md) serves this endpoint as its `ucp` scope. The UCP module provides the shopping tools.

Requests become in-process xAPI and Platform service calls, without an additional HTTP hop.

!!! note
    These pages describe UCP 3.1011.0 and higher. If you use an earlier version, see [Upgrade UCP module](upgrading.md).

[![Source code](media/source_code.png)](https://github.com/VirtoCommerce/vc-module-ucp)

[![Latest release](media/latest_release.png)](https://github.com/VirtoCommerce/vc-module-ucp/releases)

Canonical public UCP endpoints are published without the `/api` prefix.

The UCP module is a protocol adapter. It does not replace the **Catalog**, **Cart**, **Orders**, **xAPI**, **Store**, or **Marketing** modules. It provides a compact UCP-oriented HTTP surface for external clients while delegating commerce behavior to existing Virto Commerce modules.

UCP lets any compliant AI agent discover, browse, and check out a store through one endpoint. It replaces a custom integration per agent or surface. The store stays the merchant of record, keeping its own checkout, customer data, and pricing rules.

Without a common protocol, every AI surface needs its own adapter with its own contracts, authentication, and mapping. With UCP, one integration serves every compliant agent.

<div class="grid cards" markdown>

-   __Before:__

    ---

    ![Before](media/before.png)

-   __After:__

    ---

    ![After](media/after.png)

</div>


## Integration architecture

Agents connect to a single MCP endpoint. The UCP adapter delegates to existing Virto Commerce capabilities, with no data duplication and no parallel checkout.

![How it fits your stack](media/how-it-fits-stack.png){: style="display: block; margin: 0 auto;" width="700"}

## Supported ecommerce flow

UCP standardizes what shopping does rather than how a store's pages look. The same flow runs in chat, voice, or visual commerce. Each stage maps to the module's endpoints:

![Journey UCP covers](media/journey-ucp-covers.png){: style="display: block; margin: 0 auto;" }

Try our interactive demo to explore key features in action:

<div>
  <script async src="https://js.storylane.io/js/v2/storylane.js" data-verify-origin=""></script>
  <div class="sl-embed" style="position:relative;padding-bottom:calc(49.57% + 25px);width:100%;height:0;transform:scale(1)">
    <iframe loading="lazy" class="sl-demo" src="https://app.storylane.io/demo/4zux2o39dumz?embed=inline" name="sl-embed" allow="fullscreen" allowfullscreen style="position:absolute;top:0;left:0;width:100%!important;height:100%!important;border:1px solid rgba(63,95,172,0.35);box-shadow: 0px 0px 18px rgba(26, 19, 72, 0.15);border-radius:10px;box-sizing:border-box;"></iframe>
  </div>
</div>

## Key features

The module provides the following capabilities:

* **Discovery**: `/.well-known/ucp` publishes the UCP profile with the MCP endpoint and the standard capabilities. The `get_store_capabilities` tool returns the full store profile.
* **Catalog**: product search and product details through **xCatalog**.
* **Cart**: create, list, get, and replace a cart through **xCart**.
* **Hosted checkout**: the agent prepares the checkout and gives the buyer a single-use link to the Frontend checkout. The agent never handles payment.
* **Orders**: tracking by order ID, order number, or cart ID, and the order list of a signed-in buyer (UCP 3.1013.0 and higher).
* **Geography**: country and region lookup for checkout addresses.
* **Anonymous and signed-in buyers**: both use the same endpoint and tools. See [Anonymous and signed-in buyers](mcp-server.md#anonymous-and-signed-in-buyers).
* **Several stores on one Platform**: the host of the request defines the store. See [Store of request](configuration.md#store-of-request).
* **Structured errors**: machine-readable error codes with a trace ID.
* **Observability**: OpenTelemetry traces and metrics. See [Observability](configuration.md#observability).

## Architecture

The module is an in-process adapter over xAPI. A request is processed as follows:

1. A client calls a REST endpoint, or an agent calls a tool on `/ucp/mcp`. For a tool call, the MCP module first checks the token, the tool switch, and the arguments.
1. The UCP module resolves the store by the host of the request.
1. The controller or the tool calls the same UCP service. The service takes the buyer from the access token, or treats the request as anonymous.
1. Catalog, cart, and order operations are translated to GraphQL and run by `IXApiInProcessExecutor` inside the Platform process.
1. The service maps the results to UCP response models.

The MCP module is responsible for the transport, token checks, tool switches, audit, and disconnection of agents.

![Read more](media/readmore.png){: width="20"} [MCP module overview](../MCP/overview.md)

## Module structure

The module is organized into the following projects.

| Project | Purpose |
| --- | --- |
| `VirtoCommerce.UCP.Core` | Protocol models, service contracts, module constants, options, and errors. |
| `VirtoCommerce.UCP.Data` | Provider-neutral UCP application services and integration logic. |
| `VirtoCommerce.UCP.Web` | Module entry point, controllers, filters, MCP tools, and GraphQL executor. |
| `VirtoCommerce.UCP.Tests` | Unit tests. |

The module does not define a UCP database model and does not run module database migrations.

## Dependencies

UCP 3.1013.0 needs Platform 3.1097.0 and higher and the following modules:

| Module | Version |
| --- | --- |
| `VirtoCommerce.MCP` | `3.1000.0` |
| `VirtoCommerce.Xapi` | `3.1030.0` |
| `VirtoCommerce.XCatalog` | `3.1025.0` |
| `VirtoCommerce.XCart` | `3.1047.0` |
| `VirtoCommerce.XOrder` | `3.1018.0` |
| `VirtoCommerce.Store` | `3.1013.0` |
| `VirtoCommerce.Orders` | `3.1019.0` |
| `VirtoCommerce.Marketing` | `3.1010.0` |
| `VirtoCommerce.OpenTelemetry` | `3.1002.0`, optional. Used for [observability](configuration.md#observability). |

UCP 3.1011.0, the first version that uses the MCP module, needs Platform 3.1096.0 and higher.

Target framework: `.NET 10`.


<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../../MCP/building-toolsets">← Building MCP toolsets</a>
    <a href="../quickstart">Quickstart →</a>
</div>

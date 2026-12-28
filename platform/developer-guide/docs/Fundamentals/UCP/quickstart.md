# Connect Virto Start Cloud to Claude Desktop

This page sets up anonymous shopping for an existing Virto Start environment in Virto Cloud. The Frontend host exposes the UCP endpoints, and Virto Cloud routes them to the Platform, where the module runs. To let buyers use their accounts too, continue with [Sign in buyers](authenticated-buyer-setup.md).

The examples use `B2B-store` as the Store ID and `store.example.com` as the public Frontend host. Replace them with yours.

To connect Virto Start Cloud to Claude Desktop:

1. [Install the module.](#install-module)
1. [Set up the store.](#set-up-store)
1. [Update the Virto Cloud environment.](#update-virto-cloud-environment)
1. [Verify the endpoint.](#verify-endpoint)
1. [Add the connector to Claude Desktop.](#add-connector-to-claude-desktop)
1. [Run the first smoke test.](#run-first-smoke-test)

## Install module

Install UCP 3.1011.0 or higher in the Virto Start **Platform application**, together with the MCP module and the other [dependencies](overview.md#dependencies).

## Set up store

UCP takes the store from the host of the request, and the currency, language, and links from this store. In the back office, check that:

* The store is open. Its catalog is assigned, products have prices and inventory, and the search index is built.
* **Secure URL** or **URL** of the store is the Frontend host, for example, `https://store.example.com`.
* The store allows anonymous users. Otherwise, the agent asks the buyer to sign in from the first request.

## Update Virto Cloud environment

In the Virto Cloud deployment repository, open **infra/environments.yml** and route `/ucp` and `/.well-known/ucp` from the Frontend host to `platform`:

```yaml title="environments.yml"
routes:
  - host: store.example.com
    root: B2B-store
    paths:
      - path: /ucp
        route: platform
      - path: /.well-known/ucp
        route: platform
```

The `/ucp` route covers `/ucp/mcp` and all `/ucp/v1/*` endpoints. `/.well-known/ucp` needs its own route because it is outside the `/ucp` prefix.

Deploy the updated environment. If your Platform runs on several instances, [configure Redis](configuration.md#checkout-links-on-several-instances) as well.

Outside Virto Cloud, route the same paths to the Platform and pass the original host in forwarded headers.

## Verify endpoint

Open the discovery URL in a browser:

```text
https://store.example.com/.well-known/ucp
```

In the response, the `endpoint` of the services must be the MCP address on the Frontend host:

```text
https://store.example.com/ucp/mcp
```

The Frontend host must be publicly reachable from Anthropic's cloud. A host restricted to a VPN or private network cannot be used as a Claude remote connector unless the network allows Anthropic's published IP ranges.

## Add connector to Claude Desktop

Remote MCP servers are configured as Claude custom connectors. Do not put this remote URL in **claude_desktop_config.json**. That file is for locally launched MCP servers.

For an individual Claude plan:

1. Open Claude Desktop and open **Customize --> Connectors**.
1. Select **+ --> Add custom connector**.
1. Set the name to `Virto Commerce UCP`.
1. Set the remote MCP server URL to `https://store.example.com/ucp/mcp`.
1. Select **Add**.
1. In a new conversation, select **+ --> Connectors** and enable the **Virto Commerce UCP** connector.

The Virto Commerce UCP connector is now available in the conversation.

For a Team or Enterprise plan, an Owner must first add the URL under **Organization settings --> Connectors**. Each user can then connect to it and enable it for a conversation.
<br>
<br>
![Read more](media/readmore.png){: width="20"} [Anthropic's remote MCP custom connector guide](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp)

## Run first smoke test

Start a new Claude conversation with the connector enabled and send the following prompt:

**Use the Virto Commerce UCP connector. First call get_store_capabilities. Then search for products matching "printer".**

Claude should call `get_store_capabilities` and then `search_products` without asking for the store, currency, or language. In the result of `get_store_capabilities`, check `default_store_id` and the currency, language, and Frontend URL of the store.

## Troubleshooting

The table below lists common issues and what to check.

| Symptom | Check |
| --- | --- |
| Claude cannot connect. | Confirm that the Cloud environment routes `/ucp` to `platform`, the Frontend host is public, and the updated environment was deployed. |
| The connector lists no tools. | Confirm that the MCP module is installed, and that the `ucp` scope is not [switched off](configuration.md#switch-ucp-off). |
| Claude asks to sign in at once. | Confirm that the store allows anonymous users and that `UCP:AnonymousCatalog` is not `false`. |
| `missing_store_id` | Confirm that **Secure URL** or **URL** of the store has the host the agent connects to. For requests to another host, set `VirtoCommerce:Stores:DefaultStore`. |
| Search returns no products. | Confirm that the store is open, the catalog is assigned to the store, prices and inventory exist, and the search index has been built. |
| Checkout opens the wrong host. | Set **Secure URL** of the store. If the checkout page is not at `/checkout`, set the `UCP.CheckoutUrlTemplate` [store setting](configuration.md#store-settings). |
| A Team or Enterprise user cannot add the connector. | Ask an organization Owner to add the custom connector first. |


<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../overview">← Overview</a>
    <a href="../configuration">Configuration →</a>
</div>

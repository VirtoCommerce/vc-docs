# Swagger/OpenAPI Integration in Virto Commerce

The Swagger UI allows both your development team and end users to seamlessly visualize and interact with the Virto Commerce REST API resources without any implementation complexity.

Automatically generated from Virto Commerce modules, Swagger UI's visual documentation streamlines backend implementation and client-side consumption processes.

## Swagger UI integration

Access Swagger UI via the Admin portal using the `/docs` path.

Example URL: `https://{admin-portal-domain-url}/docs`

![Swagger](media/swagger-ui.png)

## Platform endpoint
Gain access to complete Swagger/OpenAPI endpoints for all modules within the Platform via the `/docs/PlatformUI/swagger.json` path.

## Module endpoint
Module-specific Swagger/OpenAPI endpoints are accessible at URLs structured as `/docs/{module-id}/swagger.json`.

Example URL: `https://{admin-portal-domain-url}/docs/VirtoCommerce.Orders/swagger.json`

## Disable Swagger UI
The Swagger UI is active by default. Starting with Platform 3.1108.0, it is off by default in Production mode. In Platform 3.1124.0 and higher, you can also limit it to administrators and users with the `platform:developer-tools:access` permission. See [Swagger](../../Configuration-Reference/appsettingsjson.md#swagger).

It can be disabled via [application settings](/platform/developer-guide/latest/Configuration-Reference/appsettingsjson#swagger) within the VirtoCommerce:Swagger node.


<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../using-llms-txt">← Using llms.txt </a>
    <a href="../generating-c-sharp-client">Generating C# client  →</a>
</div>
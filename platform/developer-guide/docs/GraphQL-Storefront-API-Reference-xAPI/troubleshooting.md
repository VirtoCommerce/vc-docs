# Errors and troubleshooting

This section covers the errors you are most likely to hit when working with xAPI and how to inspect what a request actually executed.

## Common errors

| Symptom | Cause and fix |
| --- | --- |
| `401 Unauthorized`. | The operation requires a signed-in user, but no valid token was sent. Obtain a token and add it to the request, see [Authentication](authentication.md). |
| `403 Forbidden`. | The token is valid, but the user lacks the required permissions. Authorize as a user with sufficient rights. |
| A query returns empty results or missing products. | The catalog index is not built, or the **Store serialized catalog objects in index** option is disabled. Enable the option and rebuild the index, see [Getting started](getting-started.md#presettings). |
| A mutation returns a validation error. | The input failed validation. Read the error code and message in the response `errors` array to see which field is invalid. |
| A query fails on missing arguments. | Required arguments are not supplied. Most catalog queries require `storeId`, `cultureName`, and `currencyCode`. |

## Inspecting requests in Application Insights

By default, all GraphQL requests are sent via the HTTP `POST /graphql` endpoint, and all information about the request is included in the POST request body. To show in [Application Insights](../Fundamentals/Logging/application-insights.md) which query or mutation was executed, the xAPI module records each request under its operation name, for example, `POST graphql/GetProduct`.

Give every operation a name, so you can find it in the list. Starting with xAPI 3.1036.0, operations without a name are recorded as `POST graphql`. Earlier versions do not send them to Application Insights. Errors that GraphQL handled are attached to the request as exceptions.

Starting with version 3.1031.0, the xAPI module writes this data to the OpenTelemetry activity of the request, so other OpenTelemetry exporters receive it too. This version is required for the Application Insights module 3.1007.0 and higher.

In xAPI 3.1036.0 and higher, each request has the following tags. This version requires Platform 3.1113.0 or higher.

| Tag | Content |
| --- | --- |
| `graphql.operation.name` | The name of the operation. |
| `graphql.operation.type` | `query`, `mutation` or `subscription`. |
| `graphql.operation.root_fields` | The root fields of the operation, for example `products`. |
| `graphql.request.operation_name` | The operation name sent by the client. Present only if the operation cannot be determined from the request. |
| `graphql.batch.size` | The number of operations in a batched request. |
| `graphql.error.codes` | The error codes of a failed request. |

Requests that only read the schema and have no errors are not sent to Application Insights.

!!! note
    After the upgrade from an earlier version, check dashboards and alerts that use request names. Unnamed operations now appear in the list, and a request sent with the GET method is named `GET graphql/{operation name}`.

* The general list of requests can be seen in the **Performance** tab:

    ![Performance tab](media/ai-perf.png)

* Information about failed requests and associated exceptions can be found in the **Failures** tab:

    ![Failures tab](media/ai-failure.png)

<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../multiregional-development">← Multiregional development </a>
    <a href="../PurchaseRequest/overview">AI document processing →</a>
</div>

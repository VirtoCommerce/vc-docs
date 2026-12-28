# Build MCP Toolsets

A module adds tools for AI agents as ordinary classes of the [MCP C# SDK](https://github.com/modelcontextprotocol/csharp-sdk) with Virto Commerce attributes. The MCP module takes care of sign-in, permissions, approval, and audit.

Build a toolset for a role, not for the entities of a module. A tool should answer a question or perform an action in the words of the user, for example, `get_store_overview` or `take_products_off_sale`, instead of wrapping every CRUD endpoint.

## Prepare project

1. Create a separate project, `VirtoCommerce.<Module>.MCP`, next to **Core**, **Data**, and **Web**. Reference the `VirtoCommerce.MCP.Core` package in it.
1. Add an empty class, `McpAssemblyMarker`.
1. Add `VirtoCommerce.MCP` to the dependencies in **module.manifest**. If your module must work without MCP:
    * Make the dependency optional.
    * List `VirtoCommerce.MCP.Core.dll`, `ModelContextProtocol.dll`, `ModelContextProtocol.Core.dll`, and `Microsoft.Extensions.AI.Abstractions.dll` in **module.keep**, so that the module package includes them.
    * In the next step, call `AddMcpCapabilities` only if `ModuleService.IsInstalled("VirtoCommerce.MCP")` returns `true`.
1. Register the project in `Module.Initialize`:

    ```csharp title="Module.cs"
    serviceCollection.AddMcpCapabilities<McpAssemblyMarker>();
    ```

This call registers all tools, prompts, and resources of the project. To register single classes, use `AddMcpTools<T>()`, `AddMcpPrompts<T>()`, and `AddMcpResources<T>()`.

## Add tools

```csharp title="PromotionTools.cs"
[McpServerToolType]
[McpScope(McpScopes.Admin)]
[Authorize(MarketingConstants.Security.Permissions.Read)]
public class PromotionTools
{
    [McpServerTool(Name = "search_promotions", ReadOnly = true)]
    [Description("Search promotions. Returns compact rows.")]
    public Task<object> SearchPromotions(
        IMcpPageSizeResolver pageSizeResolver,
        [Description("Words to find in the name.")] string query,
        [Description("Rows to skip, from 0.")] int? skip = null,
        [Description("Rows to return. Omit it for the default page size.")] int? take = null) { ... }

    [McpServerTool(Name = "activate_promotion", Destructive = true)]
    [Description("Activate a promotion.")]
    [Authorize(MarketingConstants.Security.Permissions.Update)]
    [McpRequiresApproval]
    public Task<object> ActivatePromotion(
        [Description("Promotion ID.")] string promotion_id,
        [Description("Show the change without making it.")] bool dryRun = false) { ... }
}
```

Follow these rules:

* Mark every tool with `[McpScope]`. A tool without it is not served on any scope. Tool names are unique within a scope.
* State who may use the tool with `[Authorize]`, `[McpPermission]`, or `[McpAnyUser]`. In a scope that requires a signed-in user, a tool without any of them is not served.
* Keep tools thin. They validate arguments and call module services, which hold the business logic.
* Do not keep state between calls. The endpoints are stateless, and a Platform often runs on several instances.
* In a tool that returns a list, take the optional `skip` and `take` arguments and resolve the page size with `IMcpPageSizeResolver`.
* To refuse a request, throw `McpException` or `McpForbiddenException` with a message the agent can pass on to the user.

### Limit data to stores

`[Authorize]` accepts only permissions granted globally. If a permission can be limited to stores, use `[McpPermission]` and narrow the data in the tool:

```csharp
[McpServerTool(Name = "search_promotions", ReadOnly = true)]
[McpPermission("marketing:read")]
public object SearchPromotions(RequestContext<CallToolRequestParams> context, string store_id = null)
{
    var grant = context.User.GetMcpPermissionGrant("marketing:read");
    var storeIds = grant.IsGlobal ? null : grant.GetScopeValues("MarketingStoreSelectedScope"); // null: every store

    if (store_id != null && !grant.Allows("MarketingStoreSelectedScope", store_id))
    {
        throw new McpForbiddenException($"You do not manage the marketing of store '{store_id}'.");
    }

    // Search only in store_id or, if it is omitted, in storeIds
    ...
}
```

!!! warning
    `[McpPermission]` only checks that the permission is granted for some store. The tool must check every argument that names a store and every object it loads by ID. If the store argument is omitted, limit the result to the stores of the grant. Otherwise, a user limited to one store can work with all of them.

## Protect actions

Choose the lightest protection that matches the risk of the action:

| Attribute | Use it for |
| --- | --- |
| None | Reading data, and changes that are safe and easy to undo. |
| `[McpRequiresConfirmation("...")]` | Changes the user can make alone. The client asks the user in the chat before the tool runs. By default, a client that cannot ask runs the tool without the question. |
| `[McpRequiresApproval]` | Changes that affect customers, cost money, or are hard to undo. A second person approves them in **Agent approvals**. |
| `[McpSensitive]` | Arguments with personal data. They are masked in the audit log and in approvals. |

A tool with `[McpRequiresApproval]` must have a `dryRun` parameter, and the dry run must have no side effects. Return `McpChangePreview` from both the dry run and the real call. **Agent approvals** shows it as a comparison of old and new values:

```csharp
var preview = new McpChangePreview { Action = "extend", ObjectType = "promotion", ObjectId = promotion.Id, DryRun = dryRun }
    .AddChange("end", promotion.EndDate, newEndDate)
    .AddWarning("Estimated extra discount cost: about 30,000 USD.");
```

If only some calls are risky, name a condition. It is a public static method of the tool class that returns `true` for the calls that need approval:

```csharp
[McpRequiresApproval(Condition = nameof(NeedsApproval))]
public Task<object> GenerateCoupons(string promotion_id, int count, bool dryRun = false) { ... }

public static bool NeedsApproval(IReadOnlyDictionary<string, JsonElement> arguments) =>
    !arguments.TryGetValue("count", out var count) || count.ValueKind != JsonValueKind.Number || count.GetInt32() > 1000;
```

An approved change runs as the approver, whose access may be wider than the access of the requester. Store the scope of the change, such as store IDs, in the arguments explicitly.

## Run bulk work

A tool that changes many objects starts a background job through `IMcpJobDispatcher` and returns at once:

```csharp
return await jobDispatcher.EnqueueAsync<GenerateCouponsJob>(requestContext, payload, new McpJobRequest
{
    Title = $"Generate {count} coupons",
    TotalCount = count,
    Preview = firstCodes,
});
```

The handler is an ordinary `IBackgroundJobHandler<TPayload>` registered with `AddBackgroundJob`. The agent follows the job with `get_job_status`. Starting with MCP 3.1006.0, the handler can record the result of the job with `context.SetMcpJobResultAsync(result, cancellationToken)`.

![Read more](media/readmore.png){: width="20"} [Creating background jobs](../Background-Jobs/creating-background-jobs.md)

## Add scope

Register a scope for another kind of agent in `Module.Initialize`:

```csharp title="Module.cs"
serviceCollection.AddMcpScope(new McpScope
{
    Name = "category-manager",
    Title = "Category Manager",
    Instructions = "Tools for category managers...",
    RequireAuthenticatedUser = true,
    Permissions = ["catalog:access"],
    ApprovalPermission = "catalog:approve",
    AllowSelfRegisteredClients = true,
});
```

`ApprovalPermission` turns approval on in the scope. In a scope without it, calls to tools marked with `[McpRequiresApproval]` are refused. `AllowSelfRegisteredClients` is off by default, and the [configuration](configuration.md#self-registered-agents) can override it.

## Extend existing toolset

A module that depends on another module can change its toolset without changing its code:

| Need | Extension point |
| --- | --- |
| Company rules in existing tools. | Register a derived service instead of the original one. |
| New tools next to the existing ones. | `AddMcpCapabilities<McpAssemblyMarker>()` with the same `[McpScope]`. |
| Another implementation of a tool. | `ConfigureMcpScope(scope, s => s.ReplaceTool<TToolType>(name))` |
| A tool the solution does not serve. | `ConfigureMcpScope(scope, s => s.RemoveTool(name))` |

### Add part to store setup

The [store admin toolset](https://docs.virtocommerce.org/platform/user-guide/mcp/store-admin-toolset/) builds the setup of a store from parts. The Store module does not reference the modules that add them. To add a part, implement `IStoreSetupPart` from `VirtoCommerce.StoreModule.Core` (Store module 3.1015.0 and higher) and register it:

```csharp title="Module.cs"
serviceCollection.AddStoreSetupPart<PaymentStoreSetupPart>();
```

The part also implements the interfaces of the duties it covers:

| Interface | Duty |
| --- | --- |
| `IStoreSetupChoices` | What can be chosen, such as the codes of payment methods. |
| `IStoreSetupState` | The current state of the store for this part, without secrets. |
| `IStoreSetupCheck` | What the store is missing. Critical findings block the opening of the store. |
| `IStoreSetupSection` | Plans the changes without side effects and applies them. |

### Add part to product setup

The [catalog toolset](https://docs.virtocommerce.org/platform/user-guide/mcp/catalog-toolset/) uses the same approach for products. The Pricing and Inventory modules add the `price` and `stock` sections this way. Implement `IProductSetupPart` from `VirtoCommerce.CatalogModule.Core` (Catalog module 3.1058.0 and higher) and register it:

```csharp title="Module.cs"
serviceCollection.AddProductSetupPart<PriceProductSetupPart>();
```

The duties are `IProductSetupState`, `IProductSetupCheck`, and `IProductSetupSection`.

## Test toolset

Add the `VirtoCommerce.MCP.Testing` package to the test project, in the same version as `VirtoCommerce.MCP.Core`. It works with any test framework.

`McpToolHarness` calls the tools in-process as a user with given permissions. No Platform or database is needed:

```csharp
var marketer = McpTestUser.Create("marketer").WithPermissions("marketing:read", "marketing:update");

await using var harness = McpToolHarness.Create<McpAssemblyMarker>(services => services
    .AddSingleton<IPromotionStore>(new FakePromotionStore()));

var result = await harness.CallAsync(marketer, "extend_promotion", new { promotion_id = "autumn-laptops", days = 7 });

Assert.Equal(McpToolCallOutcome.PendingApproval, result.Outcome);
```

`McpToolsetConventions` checks names, descriptions, permissions, dry runs, and paging of all tools of the module:

```csharp
McpToolsetConventions.Verify<McpAssemblyMarker>();
```

Then test the toolset with a real agent, signed in as a user who has only the target role, not as an administrator.

## More details

The module repository has the complete guides and samples:

* [Build an MCP toolset for a role.](https://github.com/VirtoCommerce/vc-module-mcp/blob/dev/docs/role-toolsets.md)
* [Helpers and tests for MCP toolsets.](https://github.com/VirtoCommerce/vc-module-mcp/blob/dev/docs/toolset-helpers.md)
* [Samples.](https://github.com/VirtoCommerce/vc-module-mcp/blob/dev/samples/README.md) Do not install them on a shared or production environment.


<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../configuration">← MCP configuration</a>
    <a href="../../UCP/overview">UCP module overview →</a>
</div>

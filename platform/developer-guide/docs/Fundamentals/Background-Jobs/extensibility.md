# Extensibility

Jobs are defined against `VirtoCommerce.Platform.Core` contracts and resolved from dependency injection, so a partner extends them from their own module without forking the Platform.

## Extend payload

Subclass the platform payload and register the override through `AbstractTypeFactory`. The enqueue call carries the extended instance through unchanged:

```csharp
public class CustomSendOrderEmailPayload : SendOrderEmailPayload
{
    public string Locale { get; set; }
}

AbstractTypeFactory<SendOrderEmailPayload>
    .OverrideType<SendOrderEmailPayload, CustomSendOrderEmailPayload>();
```

## Replace handler

Register your own `IBackgroundJobHandler<TPayload>` for the same payload. The last registration wins, so your handler overrides the platform default.

## Multiple handlers for one payload

Register several handlers for the same payload and enqueue the one you need:

```csharp
services.AddBackgroundJob<SendOrderEmailJob>();
services.AddBackgroundJob<ArchiveOrderJob>();

await jobs.Enqueue<SendOrderEmailJob>(payload);
await jobs.Enqueue<ArchiveOrderJob>(payload);
```

## Triggerable jobs

Every handler registered through `AddBackgroundJob` is listed in the job catalog. A triggerable handler can also be started on demand by name: from the **Background jobs** page in Admin Shell or through the REST API. Handlers are triggerable by default.

Register internal plumbing and sensitive system jobs with `triggerable: false`. They stay listed for troubleshooting, but nobody can run them with a payload of their choice:

```csharp
// Triggerable: an administrator can start it from Admin Shell
services.AddBackgroundJob<TransferAuditHistoryJob>();

// Listed, but cannot be started on demand
services.AddBackgroundJob<PurgeSecretsJob>(triggerable: false);

// Custom name used in the catalog and by the enqueue endpoint
services.AddBackgroundJob<RebuildFeedJob, RebuildFeedPayload>(name: "rebuild-product-feed");
```

The catalog name defaults to the handler type name. Recurring jobs registered through `AddRecurringJob` are triggerable as well.

!!! warning
    A user with the **background-jobs:execute** permission can start any triggerable job with a payload they write. Before you leave a job triggerable, check that its handler validates the payload and cannot do harm with an unexpected value.

To start a triggerable job from an integration, call `POST api/background-jobs/enqueue` with the job name, the payload, and optional enqueue options. The endpoint requires **background-jobs:execute** and returns the engine job ID:

```json
{
  "name": "rebuild-product-feed",
  "payload": { "storeId": "B2B-store" },
  "options": { "reportProgress": true }
}
```

An unknown name returns `404`, and a payload that does not match the handler payload type returns `400`. The endpoint refuses `options.progressNotificationId` with `400`. Set `options.reportProgress` instead: the endpoint then creates the progress notification itself.

In Admin Shell, the **Background jobs** page lists triggerable jobs, starts a job with an optional JSON payload, and shows its progress, attempts, and outcome. It requires Background Jobs module 3.1056.0 and higher, Platform 3.1114.0 and higher, and Admin Shell 3.1103.0 and higher. See [Run background jobs](https://docs.virtocommerce.org/platform/user-guide/admin-shell/background-jobs/) in the user guide.

## Report job outcome

Starting with Platform 3.1103.0, `IJobProgress` has a `Complete` method, and the `JobOutcome` enum in `VirtoCommerce.Platform.Core.Jobs` holds the possible outcomes: `Succeeded`, `Failed`, and `Canceled`. The engine calls `Complete` when a job ends:

* The handler returns: `Succeeded`.
* The final attempt fails: `Failed`, with the error.
* A requested cancel stops the job: `Canceled`.

```csharp
public interface IJobProgress
{
    Task Report(JobProgressInfo progress, CancellationToken cancellationToken = default);

    Task Complete(JobOutcome outcome, string? error = null, CancellationToken cancellationToken = default)
        => Task.CompletedTask;
}
```

The default implementation does nothing, so existing reporters and engines keep working. Override `Complete` in a custom progress reporter that must show the end of a job. Keep in mind that:

* The engine can call `Complete` more than once for the same job, for example when it runs the job again. Your implementation must tolerate a repeated call.
* A reporter that wraps another reporter, and is the one the engine completes, must override `Complete` and forward the call. Otherwise the outcome is lost.
* To send the outcome to the admin UI, send its name as a string, not a number. On Platform versions earlier than 3.1114.0, the enum shape on the live SignalR channel depends on the `PushNotifications:ScalabilityMode` setting.

The Background Jobs module 3.1056.0 uses `Complete` to close the progress notification of every job with its outcome, on every engine.

## Custom engine

A custom engine ships as its own module that depends on Background Jobs and implements `IJobEngine` plus a consumer that calls the shared `IJobDispatcher`. Reuse the provided dispatch, serialization, progress, and recurring-job services rather than reimplementing them. Run the `VirtoCommerce.BackgroundJobs.Conformance` test base against your engine to certify it.

<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../map-reduce">← Map and Reduce</a>
    <a href="../configuration">Configuration →</a>
</div>

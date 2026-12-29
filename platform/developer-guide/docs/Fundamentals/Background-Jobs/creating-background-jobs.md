# Create Background Jobs

A background job is a serializable payload plus a handler that processes it. This page shows how to define, register, enqueue, and report progress from a job.

## Define and enqueue job

To create a fire-and-forget job:

1. Define the payload, a serializable class extendable through `AbstractTypeFactory`:

    ```csharp
    public class SendOrderEmailPayload : ValueObject
    {
        public string OrderId { get; set; }
        public string CustomerEmail { get; set; }
    }
    ```

1. Implement the handler:

    ```csharp
    public class SendOrderEmailJob(IEmailSender sender)
        : IBackgroundJobHandler<SendOrderEmailPayload>
    {
        public async Task Execute(SendOrderEmailPayload payload,
            IJobExecutionContext context, CancellationToken cancellationToken = default)
        {
            await sender.Send(payload.CustomerEmail, payload.OrderId, cancellationToken);
        }
    }
    ```

1. Register the handler in the module's `Initialize` method:

    ```csharp
    services.AddBackgroundJob<SendOrderEmailJob>();
    ```

1. Enqueue the job from your code:

    ```csharp
    var payload = AbstractTypeFactory<SendOrderEmailPayload>.TryCreateInstance();
    payload.OrderId = order.Id;
    payload.CustomerEmail = order.Email;

    await jobs.Enqueue<SendOrderEmailJob>(payload);
    ```

The `Enqueue` call returns immediately. The job runs on a worker instance.

## Report progress

Long-running jobs can stream progress to the Admin UI over SignalR. Enable it at enqueue time, then report from the handler through `context.Progress`:

```csharp
await jobs.Enqueue<SendOrderEmailJob>(payload, new EnqueueOptions { ReportProgress = true });
```

```csharp
await context.Progress.Report(new()
{
    Message = "Processing item 50 of 100",
    TotalCount = 100,
    ProcessedCount = 50
}, cancellationToken);
```

The Platform turns each progress report into a live notification with a message and count. Fire-and-forget jobs skip this.

With Background Jobs module 3.1056.0 and higher, the notification also follows the job's attempts and outcome on every engine:

* The notification is created at enqueue. Each worker update carries the job ID returned by `Enqueue` and the attempt, for example attempt 1 of 4.
* A failed attempt with a retry pending keeps the notification open with the message **Attempt 1 of 4 failed, retrying** and the error.
* When the job ends, the notification is closed with the outcome: `Succeeded`, `Failed` with the error, or `Canceled`.

In Admin Shell, the notification opens the job progress page with the counts, the attempt, the elapsed time, the outcome, and a **Cancel** button. To let administrators start your job from the same page, keep it [triggerable](extensibility.md#triggerable-jobs). To show the outcome in a custom progress reporter, implement [`IJobProgress.Complete`](extensibility.md#report-job-outcome).

## Enqueue options

`EnqueueOptions` controls how a job is queued:

| Option | Description |
| --- | --- |
| Queue | Routes the job to a dedicated queue and worker pool. |
| ReportProgress | Streams progress to the Admin UI. |
| ProgressNotificationId | Reports into an existing notification instead of creating a new one. The caller owns that notification, and the job never closes it. In-process callers only: the REST enqueue endpoint refuses it. |
| UniqueKey | Deduplication hint for custom engines. The Hangfire, RabbitMQ, and In-Memory engines do not deduplicate jobs. |
| MaxRetryAttempts | Overrides the number of retries for this job. |

By default, the number of retries is set globally through `VirtoCommerce:BackgroundJobs:MaxRetryAttempts`.

!!! note
    A job can run more than once, for example after a lost connection to the broker. Make your handlers idempotent.

## Handle enqueue errors

With the RabbitMQ engine and Background Jobs module 3.1058.0 and higher, `Enqueue` can throw the following exceptions:

| Exception | Reason |
| --- | --- |
| `IOException` | The broker is not available. The job is not accepted. |
| `TimeoutException` | The broker did not confirm the job within 30 seconds. The broker can still accept the job later. |
| `JobPayloadTooLargeException` | The message exceeds the size limit of the broker. `MessageSize` contains its size. Pass IDs instead of large objects in the payload. |

If the job must not be lost, catch these exceptions and enqueue the job again later.

## Static enqueue

For migrating off direct Hangfire calls, a static helper mirrors the Hangfire API:

```csharp
using VirtoCommerce.Platform.Core.Jobs;

await BackgroundJob.Enqueue<SendOrderEmailJob>(payload);
```

The static call opens a dependency injection scope and delegates to `IBackgroundJob`. New code should inject `IBackgroundJob` instead.

<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../overview">← Overview</a>
    <a href="../recurring-jobs">Recurring jobs →</a>
</div>

# Configuration

Background Jobs is configured under the **VirtoCommerce** node in **appsettings.json**.

{% include-markdown "../../Configuration-Reference/appsettingsjson.md" start="<!--backgroundjobs-start-->" end="<!--backgroundjobs-end-->" %}

## RabbitMQ engine

When `Provider` is **RabbitMQ**, configure the broker under the **VirtoCommerce:RabbitMQ** node:

```json title="appsettings.json"
"VirtoCommerce": {
  "RabbitMQ": {
    "HostName": "localhost",
    "Port": 5672,
    "UserName": "guest",
    "Password": "guest",
    "VirtualHost": "/",
    "UseDeadLetterQueue": true,
    "DeadLetterQueueSuffix": ".dlq"
  }
}
```

Exhausted jobs are routed to a dead-letter queue named after the original queue plus the configured suffix, for example **default.dlq**.

The following optional keys tune the engine:

| Key | Default value | Description |
| --- | --- | --- |
| Uri | Empty | The AMQP address of the broker. Use it instead of the host, port, and credentials. |
| Queues | [] | Additional queues that this instance processes besides the default queue. |
| PrefetchCount | 0 | The number of unacknowledged messages per instance. With 0, it is the number of processors multiplied by `ConcurrencyPerCore`, but not more than `MaxAutoConcurrency`. |
| ConsumerDispatchConcurrency | 0 | The number of handlers that run in parallel. With 0, it follows `PrefetchCount`. |
| ConcurrencyPerCore | 10 | The target number of handlers per processor. For CPU-bound jobs, use 1 or 2. |
| MaxAutoConcurrency | 200 | The upper limit of the automatically calculated `PrefetchCount`. |
| RetryDelaySeconds | 5 | The delay before a failed job is retried. With 0, the job is retried immediately. |
| ConnectionTimeoutSeconds | 10 | The time limit of one attempt to connect to the broker. The minimum is 1. Keep it well below 30. Available with Background Jobs module 3.1058.0 and higher. |

### Broker requirements

Check the following settings of the RabbitMQ broker:

* All queues in the configuration must be available to the instance. If the broker refuses one of them, for example because it exists with other arguments, the instance processes none of the queues and logs an error until you fix it.
* In `rabbitmq.conf`, set `consumer_timeout`, in milliseconds, above the duration of your longest job. The broker's default is 30 minutes. A job that runs longer is delivered again.
* To detect a lost connection within about 80 seconds, set `heartbeat = 20` in `rabbitmq.conf`. The setting applies to every client of the broker.

### Broker outage

With Background Jobs module 3.1058.0 and higher, the engine works as follows when the broker is not available:

* Jobs are not accepted. The enqueue call fails with an `IOException`. For about 5 seconds after a failed attempt to connect, further calls fail at once.
* When the broker is available again, the engine reconnects without a restart of the Platform.

See [Handle enqueue errors](creating-background-jobs.md#handle-enqueue-errors) for the exceptions your code can receive.

### Switch from Hangfire

After you change `Provider` from Hangfire to RabbitMQ, the recurring schedules that the Background Jobs module stored in Hangfire do nothing, because the new engine schedules these jobs itself. When no instance uses the Hangfire provider anymore, delete them on the **Recurring Jobs** page of the Hangfire dashboard (**/hangfire**). Keep the schedules that modules created directly through the Hangfire API: they continue to run.

## Legacy Hangfire mode

When `Provider` is not Hangfire but `EnableLegacyHangfire` is **true**, two paths run side by side:

* The **active engine** runs new jobs, Map and Reduce, and platform recurring jobs.
* **Legacy Hangfire** keeps serving modules that still call the Hangfire API directly, over a separate SQL store.

To run without Hangfire, set `EnableLegacyHangfire` to **false**.

!!! note
    For durable legacy jobs, set `VirtoCommerce:Hangfire:JobStorageType` to a database provider. It defaults to **Memory**.

<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../extensibility">← Extensibility</a>
    <a href="../../MCP/overview">MCP module overview →</a>
</div>

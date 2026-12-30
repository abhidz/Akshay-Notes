# Error Queue, DLQ and Retry (consumers only)

Related: [Outbox-Pattern.md](Outbox-Pattern.md), [Outbox-Pattern-Duplicate-Events.md](Outbox-Pattern-Duplicate-Events.md), [ProductionPatternsRoadmap.md](ProductionPatternsRoadmap.md).

## 1. What and why

When a consumer throws, the message must not be lost and must not block the queue.

| Mechanism | What it does |
|---|---|
| Retry | Re-runs the consumer a few times for transient errors (DB timeout, service blip). |
| `_error` queue | MassTransit's dead-letter queue. After retries are exhausted the message is moved to `<queue>_error` with the exception in `MT-Fault-*` headers. |
| `_skipped` queue | Message arrived but no consumer handled it (wrong type). |

Example: `EC.NotificationService` fails, so the message lands in `EC.NotificationService_error`.

- It is MassTransit's own queue, not RabbitMQ's native dead-letter exchange. You do not configure it.
- Without retry, one failure goes straight to `_error`.
- Fix the cause, then replay from the RabbitMQ UI (Move messages or Shovel), or purge if it is test data.

## 2. Where it applies

Consumers only. Retry wraps the consume pipeline, so it does nothing for a publisher.

| Service | Retry |
|---|---|
| EC.Api (publisher) | No. The outbox delivery service already retries sending to RabbitMQ. |
| CaseInvestigation, Notification, Screening (consumers) | Yes |

## 3. Code

In each consumer's `UsingRabbitMq`, in [Notification ServiceRegistration.cs](../../../NotificationService/EC.NotificationService/EC.NotificationService/ServiceRegistration.cs#L15-L36):

```csharp
x.UsingRabbitMq((context, cfg) =>
{
    cfg.Host(...);

    // retry policy: BEFORE the receive endpoints
    cfg.UseMessageRetry(r => r.Exponential(
        retryLimit: 3,
        minInterval: TimeSpan.FromSeconds(1),
        maxInterval: TimeSpan.FromSeconds(30),
        intervalDelta: TimeSpan.FromSeconds(2)));

    cfg.ReceiveEndpoint("EC.NotificationService", e =>
    {
        e.ConfigureConsumer<CaseCreateHandler>(context);
    });
});
```

- `retryLimit: 3` means 3 retries after the first try, so 4 attempts in total, then `_error`.
- Delays grow from `minInterval` (about 1s, 3s, 7s) and never exceed `maxInterval`.
- Ignore errors that can never succeed: `r.Ignore<ArgumentException>()`.

**Order matters.** Bus-level `cfg.UseMessageRetry` only applies to endpoints configured after it. If it is placed after `ReceiveEndpoint` or `ConfigureEndpoints`, that endpoint gets no retry. Alternative: put `e.UseMessageRetry(...)` inside the `ReceiveEndpoint` block.

## 4. Test

1. Throw on purpose in a consumer and create a case.
2. The console prints "Received ..." 4 times, spaced out.
3. One message appears in `<queue>_error` with `MT-Fault-Message` and the stack trace.

## 5. Retry, outbox and inbox

| Hop | Protected by |
|---|---|
| DB to broker | Outbox |
| Broker to consumer | Retry, then `_error` |
| Retried or redelivered message runs twice | Inbox and idempotent handlers |

Retry re-runs the whole `Consume`. A `Send` or write done before the failure can happen twice, so make handlers idempotent.

## 6. Where Polly fits

| | MassTransit retry | Polly |
|---|---|---|
| Wraps | The message consume pipeline | Any code call |
| Knows about `_error` queue and inbox | Yes | No |
| Use for | Consumer failures | HTTP or DB calls to dependencies, outside the message pipeline |

Use MassTransit retry for consumers. Do not wrap a consumer in Polly as well, or attempts multiply. Add Polly only for calls to external systems, for example a screening HTTP API, and only when the consumer retry is not enough.

## 7. Next

- Delayed redelivery (`UseDelayedRedelivery`): minutes or hours between attempts for long outages.
- Circuit breaker: pause a consumer that keeps failing.

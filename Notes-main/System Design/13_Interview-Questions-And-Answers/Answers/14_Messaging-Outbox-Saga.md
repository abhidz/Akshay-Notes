# 14. Messaging: RabbitMQ, Outbox, Inbox, Saga: Answers

Questions: [01_Interview-Questions-By-Topic.md](../01_Interview-Questions-By-Topic.md) (Section 14)
Notes: [1_MassTransit-RabbitMQ-Topology](../../07_Messaging/1_MassTransit-RabbitMQ-Topology.md), [2_Outbox-Pattern](../../07_Messaging/2_Outbox-Pattern.md), [3_Outbox-Pattern-Duplicate-Events](../../07_Messaging/3_Outbox-Pattern-Duplicate-Events.md), [4_Domain-Events](../../07_Messaging/4_Domain-Events.md), [5_Error-Queue-And-Retry](../../07_Messaging/5_Error-Queue-And-Retry.md), [6_Orchestration-Saga-Customer-Onboarding](../../07_Messaging/6_Orchestration-Saga-Customer-Onboarding.md), [14_2PC-vs-Saga](../../07_Messaging/14_2PC-vs-Saga.md)

**Format for every question**
- **Say it:** the spoken answer, 30 to 60 seconds, first person. Cover it and recite from memory.
- **Why it's true:** the depth behind it, in case they dig.
- **Trap:** the follow-up they ask next, and a one-line reply.
- **More:** where to read the detail and the real code in this repo.

**Honesty note.** The repo has a working outbox on the API, a working orchestration saga, and retry plus `_error` on consumers. It has no consumer-side idempotency yet, no saga timeouts, and no Kafka. Those are marked as design only in the notes, so say "I designed" or "I would", not "I ran in production".

---

## 1. 🔥 You save to the database and publish an event. The publish fails after the commit. What is the bug and how do you fix it?

**Say it:**
"That is the dual write problem. I am changing two systems, the database and the broker, and there is no transaction that spans both. If I save first and publish second, a crash or a broker outage between them leaves a committed case with no event. Nobody downstream ever hears about it, and nothing errors. If I publish first, I can send an event for something that then fails to save. Retrying the publish in the request does not fix it, because the process can die right after the commit. The fix is the transactional outbox. In the same database transaction as the business data, I insert the message into an OutboxMessage table. A separate delivery process reads that table and publishes to the broker, and retries until it works. The commit is now the single source of truth, so either both the case and the event exist, or neither."

**Why it's true:**
- Save-then-publish gives a lost event. Publish-then-save gives a phantom event. Both are silent.
- A broker outage becomes a delay, not data loss. Rows wait in the table.
- The outbox row is written by the same `SaveChanges`, so it is atomic with the aggregate.
- The price: delivery is at-least-once, so consumers must handle duplicates (Q3).
- In my demo the API publishes through MassTransit's EF bus outbox. I stopped RabbitMQ, created 5 cases, saw 5 outbox rows, started RabbitMQ and the rows were delivered and removed.

```csharp
services.AddMassTransit(x =>
{
    x.AddEntityFrameworkOutbox<EcDbContext>(o =>
    {
        o.UseSqlServer();
        o.UseBusOutbox();   // Publish/Send now write rows in the same SaveChanges
    });
    x.UsingRabbitMq((ctx, cfg) => cfg.ConfigureEndpoints(ctx));
});

// handler: both go into one transaction
await _db.Cases.AddAsync(newCase);
await _publish.Publish(new CaseCreatedEvent { CaseId = newCase.Id }); // buffered
await _db.SaveChangesAsync(ct);                                       // case + outbox row commit together
```

**Trap:** *"Why not just wrap both in a TransactionScope?"* → "The broker is not enlisted in a DTC transaction. Even if it were, 2PC across a database and a broker is slow and fragile, so the outbox is the standard answer."

**More:** [2_Outbox-Pattern](../../07_Messaging/2_Outbox-Pattern.md) (sections 1 to 4), code: [ServiceRegistration.cs](../../../../CoreApplication/EC.Persistance/Registrations/ServiceRegistration.cs), [EcDbContext.cs](../../../../CoreApplication/EC.Persistance/EcDbContext.cs), [CaseCreateCommandHandler.cs](../../../../CoreApplication/EC.Application/Case/Create/CaseCreateCommandHandler.cs).

---

## 2. 🔥 Explain the outbox pattern. What guarantee does it give, and what does it not?

**Say it:**
"The outbox says: never publish inside the request. Write the message to a table in the same transaction as the business change. A relay reads unsent rows, publishes them, and marks or deletes them. The guarantee is that if the business change committed, the message will eventually be published. So no lost events and no phantom events. What it does not give is exactly-once delivery. The relay can publish and then crash before it marks the row, so the event goes out twice. It also does not give strict ordering across messages, and it does not cover side effects outside the database, like calling a vendor API directly. And the consumer side is a separate problem: I still need an idempotent consumer. So I say at-least-once from the producer, effectively-once after the consumer deduplicates."

**Why it's true:**
- Two relay styles: polling the table (MassTransit's delivery service, default poll about a second, tune `QueryDelay`) or log tailing with CDC (Debezium). Polling is simpler. CDC is lower latency and lighter on the DB.
- MassTransit keeps `OutboxState` with a lock so several API instances can run the relay without sending the same batch twice.
- Ordering is only roughly kept. Do not build logic that needs strict order across aggregates.
- What I monitor: age of the oldest undelivered row (delivery lag), and table size if delivery is stuck.
- Only publishes that go through the outbox are protected. Injecting `IBus` directly bypasses it.

```sql
-- the health check I would alert on: oldest undelivered message age
SELECT DATEDIFF(SECOND, MIN(SentTime), SYSUTCDATETIME()) AS OldestPendingSeconds
FROM OutboxMessage;
```

**Trap:** *"So the outbox gives exactly-once?"* → "No. It gives at-least-once publish. Exactly-once effect needs the consumer to dedupe."

**More:** [2_Outbox-Pattern](../../07_Messaging/2_Outbox-Pattern.md) (sections 3, 4.5, 4.8, 7), code: [EcDbContext.cs](../../../../CoreApplication/EC.Persistance/EcDbContext.cs).

---

## 3. Consumers receive the same message twice. How do you make processing idempotent?

**Say it:**
"First I accept that duplicates are normal, not a bug. They come from the outbox relay retrying, a lost ack, a consumer retry after a partial failure, or a replay from the error queue. So the handler must give the same result when run twice. My default is a business check backed by a unique constraint. For example, one screening per case, so I put a unique index on CaseId and insert first. If the insert hits the unique violation, another delivery already did the work and I skip. A plain 'select then insert' is not enough, because two deliveries can run in parallel and both pass the check. If there is no natural business key, I use a processed-messages table keyed on MessageId, inserted in the same transaction as the work. For external calls like email or a payment, I pass an idempotency key to the provider."

**Why it's true:**
- The unique index is the real guarantee. The `Any()` check is just a fast path.
- Catch only the unique-violation errors (SQL Server 2601 and 2627), not every `DbUpdateException`, or you hide real failures.
- The claim and the business change must be in one transaction, or a crash between them leaves you marked done with work not done.
- MassTransit's EF inbox dedupes by `(MessageId, ConsumerId)` but only within `DuplicateDetectionWindow`. A replay after hours is not caught, so keep the business constraint as well.
- Idempotent does not mean "ignore". A repeated "Add 10 to balance" must not add 20. Use set-style or versioned updates.

```csharp
public async Task Consume(ConsumeContext<StartScreeningCommand> context)
{
    _db.ScreeningRequests.Add(new ScreeningRequest(context.Message.CaseId)); // unique index on CaseId
    try { await _db.SaveChangesAsync(); }
    catch (DbUpdateException ex) when (ex.InnerException is SqlException { Number: 2601 or 2627 })
    {
        _logger.LogInformation("Case {CaseId} already handled", context.Message.CaseId);
        return;   // duplicate delivery, safe to ack
    }
    // ... start screening
}
```

**Trap:** *"Why not just use the inbox and skip the constraint?"* → "The inbox only remembers for a window and only matches the same MessageId. The constraint is permanent and matches the business fact."

**More:** [3_Outbox-Pattern-Duplicate-Events](../../07_Messaging/3_Outbox-Pattern-Duplicate-Events.md) (sections 2, 5, 6), [33_Idempotency-And-Safe-Retries](../../08_HTTP-Resilience/33_Idempotency-And-Safe-Retries.md). Code (handlers that still need this, honest gap): [StartScreeningCommandHandler.cs](../../../../ScreeningService/EC.ScreeningService/EC.ScreeningService/Handlers/StartScreeningCommandHandler.cs), [CaseCreateHandler.cs](../../../../NotificationService/EC.NotificationService/EC.NotificationService/Handlers/CaseCreateHandler.cs).

---

## 4. Outbox vs inbox: why do you need both?

**Say it:**
"They protect two different hops. The outbox protects the sender: the business change and the outgoing message commit atomically, so nothing is lost between my database and the broker. The inbox protects the receiver: it records which message ids I already processed, so a redelivery does not do the work twice. If I only have the outbox, I never lose a message but I may process it twice. If I only have an inbox, I can still lose a message when my service crashes between saving and publishing. Together they give me the closest practical thing to exactly-once: at-least-once delivery plus deduplication on the consumer. There is a third use: a consumer that writes to its own database and then sends a follow-up message needs both, in one transaction, so MassTransit's consumer outbox does that."

**Why it's true:**
- Outbox tables protect the sender. Inbox tables protect the receiver. Both live in the same database as the business tables, because that is what makes the transaction possible.
- In my API only the outbox is wired up, so `InboxState` is empty. The inbox fills when a consumer uses `UseEntityFrameworkOutbox` on its endpoint.
- The saga in my repo uses the outbox on its endpoint so the state change and the outgoing command commit together.

```csharp
cfg.ReceiveEndpoint("EC.ScreeningService", e =>
{
    e.UseEntityFrameworkOutbox<ScreeningDbContext>(context); // inbox dedupe + consumer outbox
    e.ConfigureConsumer<StartScreeningCommandHandler>(context);
});
```

**Trap:** *"Does the inbox replace idempotent handlers?"* → "No. It covers the same MessageId inside a window. Business constraints cover everything else."

**More:** [2_Outbox-Pattern](../../07_Messaging/2_Outbox-Pattern.md) (section 4.8, the 3 tables), [3_Outbox-Pattern-Duplicate-Events](../../07_Messaging/3_Outbox-Pattern-Duplicate-Events.md) (5.3). Code: [Onboarding ServiceRegistration.cs](../../../../Onboarding/EC.OnboardingService/EC.OnboardingService/ServiceRegistration.cs) (outbox on the saga endpoint).

---

## 5. How do you order messages when you have competing consumers?

**Say it:**
"With competing consumers there is no global order, because two consumers take messages from the same queue in parallel. So I ask what really needs ordering. Usually it is order per entity, for example all events for one order id, not across all orders. Then I make sure that all messages for the same key are handled by one consumer at a time. In RabbitMQ I can do that with the consistent-hash exchange so each key always lands in the same queue, with one consumer per queue. In MassTransit I can partition in-process with `UsePartitioner` on the key. In Kafka it is built in: same key, same partition. If ordering cannot be guaranteed, I design handlers to tolerate it: carry a version or sequence number and ignore stale updates. I avoid strict ordering unless the domain truly needs it, because it costs throughput."

**Why it's true:**
- Prefetch above 1 with multiple consumers means message 2 can finish before message 1. Redelivery after a failure also reorders.
- A single consumer with prefetch 1 is ordered but does not scale. A single-active-consumer queue gives failover with order.
- Version check pattern: `UPDATE ... WHERE Version = @expected`. A message with an old version is dropped.
- The saga in my repo avoids this by keying on `CorrelationId` and using `RowVersion` optimistic concurrency, so two messages for the same customer cannot overwrite each other.

```csharp
// MassTransit: process messages with the same key one at a time inside this endpoint
e.UsePartitioner(partitionCount: 8, context => context.Message.OrderId);

// version guard: stale event is ignored
var rows = await _db.Database.ExecuteSqlInterpolatedAsync(
    $"UPDATE Orders SET Status = {msg.Status}, Version = {msg.Version} WHERE Id = {msg.OrderId} AND Version < {msg.Version}");
```

**Trap:** *"Can you have strict order and many consumers?"* → "Only per key. Partition by the key so each key has one worker."

**More:** [1_MassTransit-RabbitMQ-Topology](../../07_Messaging/1_MassTransit-RabbitMQ-Topology.md) (4.6 behaviours), [6_Orchestration-Saga](../../07_Messaging/6_Orchestration-Saga-Customer-Onboarding.md) (section 8, RowVersion). Code: [OnboardingState.cs](../../../../Onboarding/EC.OnboardingService/EC.OnboardingService/OnboardingState.cs).

---

## 6. A poison message keeps failing. Walk through retries, the error queue and what the team does next.

**Say it:**
"A poison message is one that will never succeed, for example bad data or a bug. The flow is: the consumer throws, the retry policy re-runs it a few times with exponential backoff, for example 1, 3 and 7 seconds. When retries are used up, MassTransit moves it to the `_error` queue with the exception and stack trace in the headers, so the main queue is not blocked. Then the team acts. An alert fires on error queue depth. Someone inspects the message and the fault headers, finds the cause, and fixes the code or the data. Then they replay it back to the original queue with a move or shovel, which is safe only because the handler is idempotent. They never delete without looking. For long outages I add delayed redelivery, minutes between attempts, and a circuit breaker so a failing dependency is not hammered."

**Why it's true:**
- `retryLimit: 3` means 4 attempts in total, then `_error`.
- Retry config must be set before the receive endpoints at bus level, or that endpoint gets none. This is an easy mistake.
- Unhandled message types go to `_skipped`, not `_error`.
- Without a limit, a poison message loops forever and blocks the queue. With prefetch 28 it also pins up to 28 messages.
- Replay after hours: the downstream state may have changed, so the handler needs to be tolerant.

```csharp
cfg.UseMessageRetry(r =>
{
    r.Exponential(3, TimeSpan.FromSeconds(1), TimeSpan.FromSeconds(30), TimeSpan.FromSeconds(2));
    r.Ignore<ArgumentException>();        // will never succeed, go straight to _error
});
cfg.UseDelayedRedelivery(r => r.Intervals(TimeSpan.FromMinutes(5), TimeSpan.FromMinutes(30)));
```

**Trap:** *"Retry plus a publish inside the consumer: any problem?"* → "Yes. Retry re-runs the whole Consume, so a send done before the failure happens again. Use the consumer outbox and idempotent logic."

**More:** [5_Error-Queue-And-Retry](../../07_Messaging/5_Error-Queue-And-Retry.md) (sections 1 to 5, 7). Code: [Notification ServiceRegistration.cs](../../../../NotificationService/EC.NotificationService/EC.NotificationService/ServiceRegistration.cs) (retry policy before endpoints).

---

## 7. Transient vs permanent errors: how do you tell them apart in code and why does it matter?

**Say it:**
"Transient means trying again can succeed: a timeout, a deadlock victim, a 503, a connection reset. Permanent means it will fail every time: a validation error, a missing required field, a 400, a business rule refusal. It matters because retrying a permanent error wastes capacity, delays everything behind it and floods the logs. And not retrying a transient error loses work for no reason. In code I classify by exception type or by HTTP status. I let transient ones fall into the retry policy, and I tell the policy to ignore the permanent ones so they go straight to the error queue. A business refusal is not even an exception: I publish a result event like ScreeningFailed, because throwing causes retries and then error queue noise."

**Why it's true:**
- SQL Server transient examples: 1205 deadlock, -2 timeout, 40613 or 40501 in Azure SQL. Use `EnableRetryOnFailure` in EF for those.
- HTTP: 408, 429, 5xx are retryable. Other 4xx are not. Respect `Retry-After`.
- Do not stack retries. MassTransit retry on the consumer plus Polly around the same HTTP call multiplies attempts. Pick one layer per call.
- Unknown errors: default to a bounded retry, then `_error`. Never infinite.

```csharp
cfg.UseMessageRetry(r =>
{
    r.Handle<TimeoutException>();
    r.Handle<HttpRequestException>(e => e.StatusCode is null or >= HttpStatusCode.InternalServerError
                                        or HttpStatusCode.TooManyRequests);
    r.Ignore<ValidationException>();
    r.Exponential(3, TimeSpan.FromSeconds(1), TimeSpan.FromSeconds(30), TimeSpan.FromSeconds(2));
});
```

**Trap:** *"A 409 conflict from a downstream call. Retry?"* → "Usually not blindly. Re-read state first. A conflict often means someone already did it, which for an idempotent handler is success."

**More:** [5_Error-Queue-And-Retry](../../07_Messaging/5_Error-Queue-And-Retry.md) (3, 6), [31_Retry](../../08_HTTP-Resilience/31_Retry.md), [33_Idempotency-And-Safe-Retries](../../08_HTTP-Resilience/33_Idempotency-And-Safe-Retries.md). Code: [Notification ServiceRegistration.cs](../../../../NotificationService/EC.NotificationService/EC.NotificationService/ServiceRegistration.cs).

---

## 8. 🔥 Orchestration vs choreography saga: when do you choose each?

**Say it:**
"In choreography, each service reacts to events from others and nobody owns the flow. In orchestration, one coordinator, a state machine, sends commands and decides the next step from the replies. I choose choreography for short flows, two or three steps, where I am mainly telling the world something happened, like CaseCreated. I choose orchestration when the process is long, strictly ordered, has failure branches, needs timeouts or compensation, or when the business needs to ask where is customer X stuck. In my demo I built customer onboarding as an orchestration: verify ID, screen against watchlists, then approve or reject. One state machine row per customer is also the audit trail. The risk of orchestration is the coordinator becoming a god object, so I keep it to process state and routing only, no business logic."

**Why it's true:**
- Choreography problems as it grows: hidden cyclic dependencies, changing a step touches many services, nobody can answer "what state is this in".
- Orchestration problems: coordinator is another thing to run and scale, and it can attract business logic.
- Participants never know the saga exists. They take a command and return an event with a CorrelationId.
- Commands go with `Send` (one owner). Events go with `Publish`.
- Production hardening in my saga: its own DB, outbox on the saga endpoint, optimistic concurrency, retry for early messages, fault on missing instance.

```csharp
During(VerifyingId,
    When(IdVerificationCompleted, ctx => ctx.Message.Outcome == IdVerificationOutcome.Verified)
        .Send(ctx => new ScreenCustomerCommand { CustomerId = ctx.Saga.CorrelationId })
        .TransitionTo(Screening),
    When(IdVerificationCompleted, ctx => ctx.Message.Outcome != IdVerificationOutcome.Verified)
        .Send(ctx => new CloseCustomerAccountCommand { /* ... */ })
        .TransitionTo(Rejected));
```

**Trap:** *"Is orchestration a single point of failure?"* → "The state is persisted, so a restarted or second instance resumes. It is a dependency, not a SPOF, if I run it HA with optimistic concurrency."

**More:** [6_Orchestration-Saga-Customer-Onboarding](../../07_Messaging/6_Orchestration-Saga-Customer-Onboarding.md) (sections 3, 4, 8, 9), [14_2PC-vs-Saga](../../07_Messaging/14_2PC-vs-Saga.md). Code: [OnboardingStateMachine.cs](../../../../Onboarding/EC.OnboardingService/EC.OnboardingService/OnboardingStateMachine.cs), [OnboardingState.cs](../../../../Onboarding/EC.OnboardingService/EC.OnboardingService/OnboardingState.cs), [Onboarding ServiceRegistration.cs](../../../../Onboarding/EC.OnboardingService/EC.OnboardingService/ServiceRegistration.cs).

---

## 9. A saga step fails halfway through. How do compensating actions work and what if the compensation fails?

**Say it:**
"A saga has no rollback, because every step already committed in its own service. So each step that has a side effect gets a compensating action, a business undo: charge becomes refund, reserve stock becomes release stock, create order becomes cancel order. When step 3 fails, the orchestrator runs the compensations for steps 2 and 1, in reverse order. Compensations must be idempotent, because they will be retried, and they must be designed to always be possible, for example cancel is allowed even if already cancelled. If a compensation itself fails, I retry it with backoff because it is the same message pattern. If it keeps failing, it goes to the error queue and raises an alert, and a human or a runbook finishes it. The saga stays in a Compensating state so the stuck item is visible, never silently lost. Some steps cannot be undone, like an email sent, so I put those last."

**Why it's true:**
- Order the steps: put steps that are hard to undo at the end, and cheap reversible ones first.
- Semantic locks: while the saga runs, the order shows Pending, not Confirmed, so users never see half-done state as final.
- Compensation can be impossible (money already withdrawn by customer). That is a business process, refund by other means, not a code problem.
- In my repo the failure branches exist (ID rejected or screening hit sends CloseAccount and publishes Rejected). Full compensation of earlier steps is listed as still to do. Say so.

```csharp
During(AwaitingStock,
    When(StockFailed)
        .Publish(ctx => new RefundPayment(ctx.Saga.OrderId))   // idempotent: refund by OrderId, once
        .TransitionTo(Compensating));

During(Compensating,
    When(PaymentRefunded).Publish(ctx => new OrderCancelled(ctx.Saga.OrderId)).TransitionTo(Cancelled));
```

**Trap:** *"What if the refund call times out and you do not know if it happened?"* → "I call it again with the same idempotency key. If it already happened, the provider returns the original result."

**More:** [14_2PC-vs-Saga](../../07_Messaging/14_2PC-vs-Saga.md) (section 3), [6_Orchestration-Saga](../../07_Messaging/6_Orchestration-Saga-Customer-Onboarding.md) (6.3 fail paths, 11 roadmap). Code: [OnboardingStateMachine.cs](../../../../Onboarding/EC.OnboardingService/EC.OnboardingService/OnboardingStateMachine.cs).

---

## 10. Saga timeouts: what happens when a step never replies?

**Say it:**
"Without a timeout the saga sits in that state forever, and the customer is never approved or rejected, and nobody knows. So every state that waits for another service needs an exit. When the saga enters Screening it schedules a timeout message to itself, say in 10 minutes, and stores the token. If the real reply arrives first, it unschedules the timer. If the timer fires first, the saga takes the failure path: for onboarding it closes the account, publishes Rejected with the reason, and moves to a final state. I also expose a status endpoint and an alert on sagas stuck in a non-final state longer than the SLA, as a backstop. The scheduler must be durable, otherwise a restart loses timers."

**Why it's true:**
- MassTransit has `Schedule` in the state machine. Options for the scheduler: RabbitMQ delayed-message plugin, Quartz (in-memory loses timers on restart, persistent store survives), or a broker with native scheduling.
- Late reply after timeout: the saga is already Rejected, so ignore it (`Ignore` in that state). Otherwise you get unhandled-event noise.
- Pick timeout values from the real p99 of the step plus margin, not a guess.
- In my repo this is design only, not implemented. Say that.

```csharp
public Schedule<OnboardingState, ScreeningTimeout> ScreeningTimeoutSchedule { get; private set; } = null!;

Schedule(() => ScreeningTimeoutSchedule, x => x.ScreeningTimeoutTokenId, s =>
{
    s.Delay = TimeSpan.FromMinutes(10);
    s.Received = r => r.CorrelateById(c => c.Message.CorrelationId);
});
```

```sql
-- backstop: sagas stuck longer than 30 minutes
SELECT CorrelationId, CurrentState, UpdatedAtUtc FROM OnboardingState
WHERE CurrentState NOT IN ('Approved','Rejected') AND UpdatedAtUtc < DATEADD(MINUTE,-30,SYSUTCDATETIME());
```

**Trap:** *"Timer fires but the reply was already in flight."* → "Both are handled: whichever the saga processes first wins, and in the other state the second message is ignored."

**More:** [6_Orchestration-Saga](../../07_Messaging/6_Orchestration-Saga-Customer-Onboarding.md) (11.1 timeouts, 11.2 late events). Code: [OnboardingStateMachine.cs](../../../../Onboarding/EC.OnboardingService/EC.OnboardingService/OnboardingStateMachine.cs), [OnboardingState.cs](../../../../Onboarding/EC.OnboardingService/EC.OnboardingService/OnboardingState.cs).

---

## 11. 2PC vs saga: why do microservices avoid distributed transactions?

**Say it:**
"Two-phase commit asks every participant to prepare, which locks their rows, and then commit. It gives strong consistency, but it has real costs across services. Locks are held while waiting for the slowest participant. The coordinator is a single point of failure: if it dies between the phases, participants stay locked and in doubt. Everything must be up at once, so availability multiplies down. And every participant has to support it, but REST APIs, Kafka, and most NoSQL stores do not. So microservices use sagas: a chain of local transactions with compensating actions. I give up strong consistency and accept eventual consistency, and in return there are no cross-service locks and services can be down temporarily because messages wait. 2PC is still fine in a narrow case, like two SQL Server databases in one trust boundary at low volume. And the best design keeps one business operation inside one service and one database."

**Why it's true:**
- In .NET, 2PC means MSDTC through `TransactionScope`, which promotes to a distributed transaction when it sees a second connection. Not supported in many cloud and container setups.
- Saga cost: you write compensations, they must be idempotent, and the system is temporarily inconsistent. UI should show Pending.
- Availability math: if each of 3 services is 99.9 percent available and all must be up, you get about 99.7 percent.

```csharp
using var scope = new TransactionScope(TransactionScopeAsyncFlowOption.Enabled);
await orderDb.SaveChangesAsync();
await paymentDb.SaveChangesAsync();   // second DB: promoted to MSDTC
scope.Complete();                     // 2PC runs here
```

**Trap:** *"So sagas are always better?"* → "No. If you need strict atomicity and it is inside one boundary, a local transaction or even 2PC is simpler and safer."

**More:** [14_2PC-vs-Saga](../../07_Messaging/14_2PC-vs-Saga.md) (sections 2 to 5).

---

## 12. 🧠 "Exactly once delivery" – is it possible? What do you actually build?

**Say it:**
"Exactly-once delivery over an unreliable network is not possible in general. If I send and get no ack, I cannot tell whether the message or the ack was lost, so I either resend and risk a duplicate, or do not resend and risk a loss. What is possible is exactly-once effect. I get that by combining at-least-once delivery with idempotent processing. Concretely: outbox on the producer so nothing is lost, retries and acks on the broker, and an idempotent consumer using a unique business constraint or a processed-message table, committed in the same transaction as the work. When a vendor says exactly-once, like Kafka transactions, it holds only inside their system boundary, for example read-process-write within Kafka. The moment there is an external side effect, I need an idempotency key."

**Why it's true:**
- It is the Two Generals problem in practice.
- Kafka's idempotent producer removes duplicates from producer retries within a partition. Transactions with `read_committed` extend this for Kafka to Kafka flows. Writing to SQL Server from a consumer is outside that boundary.
- For a payment API call, pass the same idempotency key on every retry so the provider dedupes.

```csharp
// effect-once: claim and business change in one transaction
await using var tx = await _db.Database.BeginTransactionAsync(ct);
_db.ProcessedMessages.Add(new ProcessedMessage { MessageId = context.MessageId!.Value }); // PK = dedupe
ApplyBusinessChange();
await _db.SaveChangesAsync(ct);    // duplicate -> PK violation -> skip
await tx.CommitAsync(ct);
```

**Trap:** *"Then what does MassTransit's inbox give?"* → "Exactly-once effect inside the dedupe window for that consumer, not forever and not for external calls."

**More:** [3_Outbox-Pattern-Duplicate-Events](../../07_Messaging/3_Outbox-Pattern-Duplicate-Events.md) (sections 3, 5.2, 5.4), [23_Kafka-Basics](../../07_Messaging/23_Kafka-Basics.md) (section 7 notes this is not covered in depth).

---

## 13. At-most-once, at-least-once, exactly-once: which for emails, payments, and analytics?

**Say it:**
"I choose by the cost of a lost message versus the cost of a duplicate. Analytics events: at-most-once or at-least-once is fine, because losing a few clicks or counting a few twice does not change the answer, and it is the cheapest. Emails: at-least-once with a dedupe, because losing a password reset or a statement is bad, and a duplicate email is annoying but harmless, so I record a NotificationSent row with a unique key before sending. Payments: at-least-once delivery plus a strict idempotency key, so the effect is exactly-once. A lost payment is a business loss, and a double charge is worse. I would never design payments as at-most-once, and I never assume the broker alone gives exactly-once."

**Why it's true:**
- At-most-once: ack before processing, so a crash loses the message. At-least-once: ack after processing, so a crash causes redelivery.
- Payments also need an audit trail and reconciliation jobs, because retries can still leave unknown outcomes, like a timeout after the provider charged.
- Pick per message type, not one policy for the whole system.

```csharp
// email: claim first, send only if the claim succeeded
_db.NotificationsSent.Add(new NotificationSent(caseId, "CaseCreated"));   // unique (CaseId, Type)
await _db.SaveChangesAsync();         // throws on duplicate: skip send
await _mail.SendAsync(msg, idempotencyKey: $"{caseId}:CaseCreated");
```

**Trap:** *"Claim then send: what if the send fails after the claim?"* → "Then the email is lost. For must-deliver mail I mark Sent after sending, accept a rare duplicate, and use a provider idempotency key to absorb it."

**More:** [3_Outbox-Pattern-Duplicate-Events](../../07_Messaging/3_Outbox-Pattern-Duplicate-Events.md) (5.4, section 7). Code: [NotificationService CaseCreateHandler.cs](../../../../NotificationService/EC.NotificationService/EC.NotificationService/Handlers/CaseCreateHandler.cs) (the consumer that would carry this check).

---

## 14. Domain events vs integration events: where is the boundary?

**Say it:**
"A domain event is an in-process fact inside one bounded context: CaseCreatedDomainEvent. The aggregate records it, and a MediatR handler reacts, in the same process and ideally the same transaction. It is not sent over the network and I can change it freely. An integration event is a public contract between services: CaseCreatedEvent in a shared message project, sent through the broker. Other teams depend on it, so it is versioned and designed carefully, and it carries only what consumers need. The boundary is the process and the team. A domain event handler is where I translate: it maps the internal event into an integration event and publishes it through the outbox. Not every domain event becomes an integration event, and I do not leak internal domain types to other services."

**Why it's true:**
- In my repo the entity constructor raises the domain event, a `SaveChanges` interceptor dispatches it before commit, and the handler publishes the integration event into the outbox. So the case and the outbox row still commit together.
- Domain events are cleared before dispatch so a retry does not dispatch twice.
- Benefit: any code path that creates a Case now raises the event, instead of each handler remembering to publish.
- Cost: more classes, and in-transaction handlers must stay light, no external calls.

```csharp
// domain event handler = the translation point
public async Task Handle(CaseCreatedDomainEvent n, CancellationToken ct) =>
    await _publishEndpoint.Publish(new CaseCreatedEvent { CaseId = n.CaseId, CorrelationId = n.CaseId }, ct);
```

**Trap:** *"Why not publish the domain event itself on the bus?"* → "Then every internal change becomes a public contract and a breaking change for other teams."

**More:** [4_Domain-Events](../../07_Messaging/4_Domain-Events.md) (sections 2 to 6). Code: [CaseCreatedDomainEventHandler.cs](../../../../CoreApplication/EC.Application/Case/Create/CaseCreatedDomainEventHandler.cs), [DomainEventInterceptor.cs](../../../../CoreApplication/EC.Persistance/Interceptors/DomainEventInterceptor.cs), [BaseEntity.cs](../../../../CoreApplication/EC.Domain/BaseEntity.cs), [Case.cs](../../../../CoreApplication/EC.Domain/Case.cs).

---

## 15. How do you change the schema of an event without breaking old consumers?

**Say it:**
"I treat an event contract as a public API. Safe changes are additive: add a new optional field, and consumers that do not know it ignore it. Do not remove, rename or change the type of a field, and do not change the meaning of a field. If I need a breaking change, I publish a new version, for example `CaseCreatedV2`, alongside the old one for a transition period, with both published until all consumers have moved, then retire V1. Consumers follow the tolerant reader rule: read only what they need and ignore unknown fields. With MassTransit there is one more trap: the exchange name comes from the namespace and class name, so renaming or moving the class creates a new exchange and old consumers silently stop receiving. I also keep contracts in a small shared package and run contract tests."

**Why it's true:**
- JSON serializers ignore unknown properties by default, which makes additive changes safe.
- Old messages sitting in a queue or an error queue still have the old shape. Consumers must handle both during the replay window.
- Events that are stored long term, as in event sourcing, need upcasters or a schema registry (Avro or Protobuf with compatibility rules) on Kafka.
- Never reuse a field name with a new meaning.

```csharp
public class CaseCreatedEvent            // v1 stays
{
    public int CaseId { get; set; }
    public Guid CorrelationId { get; set; }
    public string? Priority { get; set; } // added later: nullable, consumers that ignore it keep working
}
```

**Trap:** *"Producer deploys first and adds a required field. What breaks?"* → "Old consumers ignore it, fine. If new consumers deploy first and require it, old messages break them. So make new fields optional until all producers are upgraded."

**More:** [1_MassTransit-RabbitMQ-Topology](../../07_Messaging/1_MassTransit-RabbitMQ-Topology.md) (4.6, renaming creates a new exchange), [27_Event-Sourcing](../../10_Architecture-And-Distributed-Theory/27_Event-Sourcing.md). Code: [CaseCreatedEvent.cs](../../../../CoreApplication/EC.Message/CaseCreatedEvent.cs).

---

## 16. Queue depth is growing. How do you diagnose and fix it?

**Say it:**
"Growing depth means arrival rate is higher than processing rate. I find out which one changed. First I check the rates: publish rate versus ack rate in the broker UI, and consumer count. Was there a spike in publishing, or did consumers slow down or die? Then I look at consumer side: processing time per message, error and retry rate, because a burst of failures with retries multiplies work. Then dependencies: is a database or third-party call slow, with threads blocked? Fixes depend on the cause. Scale out consumers, which works with competing consumers on the same queue. Raise concurrency or prefetch carefully. Fix the slow dependency or batch the work. If it is a poison message loop, send it to the error queue. And protect upstream: rate limit or shed load. A long term guard is an alert on queue age or depth growth, not just a fixed depth."

**Why it's true:**
- Little's law: consumers needed is roughly arrival rate times average processing time. 200 msg/s at 100 ms each needs about 20 concurrent handlers.
- More consumers does not help if the bottleneck is one shared database or an ordered partition.
- Prefetch too high gives uneven load across consumers and big redelivery after a crash. Too low wastes round trips.
- Unacked count high means consumers are busy or stuck. Ready count high with unacked low means no consumers or no capacity.
- Also watch broker memory and disk. Deep queues can trigger flow control and slow publishers.

```csharp
cfg.ReceiveEndpoint("EC.NotificationService", e =>
{
    e.PrefetchCount = 32;
    e.ConcurrentMessageLimit = 16;       // handlers running at once per instance
    e.ConfigureConsumer<CaseCreateHandler>(context);
});
```

**Trap:** *"Just add 10 more consumers?"* → "Only if the work scales. If they all hit the same locked table, I just add contention."

**More:** [1_MassTransit-RabbitMQ-Topology](../../07_Messaging/1_MassTransit-RabbitMQ-Topology.md) (0.1 prefetch, 5.5.1 receiver down drains on start), [9_Metrics](../../09_Observability/9_Metrics.md), [26_SLO-SLI-And-Alerting](../../09_Observability/26_SLO-SLI-And-Alerting.md). Code: [Notification ServiceRegistration.cs](../../../../NotificationService/EC.NotificationService/EC.NotificationService/ServiceRegistration.cs).

---

## 17. How do you handle a consumer that must call a slow third-party API?

**Say it:**
"I do not let a slow vendor control my whole system. First, timeouts on every call, so a hang cannot hold a consumer thread. Then bound the damage with a limited concurrency on that endpoint, a bulkhead, so slow calls cannot use all the consumers. Retry with backoff and jitter for transient errors, respecting 429 and Retry-After, and a circuit breaker so I stop calling while the vendor is down. The queue absorbs the backlog. That is the point of async messaging. I send an idempotency key so retries are safe. If their rate limit is the real cap, I set the consumer concurrency to match it, or use a dedicated queue for that vendor so the backlog does not block other work. For very long vendor work, I switch to async callback or polling and let a saga wait with a timeout."

**Why it's true:**
- Consumer thread pool is a shared resource. One slow dependency with no timeout slowly eats all of it, a classic cascading failure.
- Dedicated queue per slow dependency isolates it from fast flows.
- Use message retry or Polly, not both on the same call.
- After retries, the message goes to `_error` or delayed redelivery, and the team replays after the vendor recovers.

```csharp
services.AddHttpClient<IScreeningVendor>()
    .AddResilienceHandler("vendor", b => b
        .AddTimeout(TimeSpan.FromSeconds(5))
        .AddRetry(new HttpRetryStrategyOptions { MaxRetryAttempts = 3, BackoffType = DelayBackoffType.Exponential, UseJitter = true })
        .AddCircuitBreaker(new HttpCircuitBreakerStrategyOptions()));

e.ConcurrentMessageLimit = 4;   // match the vendor's rate limit
```

**Trap:** *"Vendor is down for 3 hours. What happens to messages?"* → "They wait in the queue or move to the error queue after retries, and I replay them later. Nothing is lost, and handlers are idempotent."

**More:** [5_Error-Queue-And-Retry](../../07_Messaging/5_Error-Queue-And-Retry.md) (section 6, where Polly fits), [34_Circuit-Breaker](../../08_HTTP-Resilience/34_Circuit-Breaker.md), [35_Bulkhead-Isolation](../../08_HTTP-Resilience/35_Bulkhead-Isolation.md), [30_Timeouts](../../08_HTTP-Resilience/30_Timeouts.md), [39_DotNet-Implementation-POC](../../08_HTTP-Resilience/39_DotNet-Implementation-POC.md).

---

## 18. 🧠 Why did you pick RabbitMQ and not Kafka for this? When would you switch?

**Say it:**
"My workload is task and event routing between services: a case is created, notify, start investigation, start screening. Each message is work to be done once per consumer, I want per-message acks, retries, a dead letter queue, routing and delays. That is what RabbitMQ is built for, with MassTransit on top, and the volume is far below what needs Kafka. I would switch to Kafka when the requirements change: very high throughput, hundreds of thousands of events per second; many independent consumers who each need the full stream; the need to replay history, for example a new service backfilling 30 days or fixing a consumer bug by resetting offsets; or stream processing and analytics. The trade-off is that Kafka is more to operate and has weaker per-message retry and routing, so I would likely run both: RabbitMQ for commands and workflows, Kafka for the event backbone."

**Why it's true:**
- RabbitMQ deletes after ack, has routing (exchanges), per-message retry, TTL and delays, priority. Kafka keeps messages for retention, consumers track offsets, ordering is per partition.
- Switching costs: no per-message ack, so poison messages need their own pattern (retry topics, DLQ topic). Ordering model and partition key design become critical.
- MassTransit supports Kafka through a rider, but the semantics differ, so it is not a drop-in swap.
- Honest limit: this repo has no Kafka code. The comparison is from the notes and general knowledge, not a measured benchmark.

**Trap:** *"Why not Kafka from day one for future-proofing?"* → "Operational cost and a mismatch with task semantics. I would add it when I have a real replay or throughput need."

**More:** [23_Kafka-Basics](../../07_Messaging/23_Kafka-Basics.md) (section 3), [1_MassTransit-RabbitMQ-Topology](../../07_Messaging/1_MassTransit-RabbitMQ-Topology.md). Code: [Notification ServiceRegistration.cs](../../../../NotificationService/EC.NotificationService/EC.NotificationService/ServiceRegistration.cs), [Persistance ServiceRegistration.cs](../../../../CoreApplication/EC.Persistance/Registrations/ServiceRegistration.cs). Related: next file [15_Kafka-Basics.md](15_Kafka-Basics.md) Q5.

---

### Quick recall
Dual write: commit then publish loses events, fix with outbox (same transaction, relay publishes, at-least-once). Consumers dedupe with a unique business constraint, or a processed-message table, plus inbox for consumer-side outbox. Order per key by partitioning, not globally. Poison message: bounded exponential retry, then `_error`, alert, fix, replay. Classify transient vs permanent, and ignore permanent ones. Choreography for short fan-out, orchestration for long ordered flows with timeouts and compensation. Compensations are idempotent business undo. Every waiting state needs a timeout. 2PC locks and blocks, sagas trade strong for eventual consistency. Exactly-once delivery is impossible, exactly-once effect is at-least-once plus idempotency. Event contracts: additive changes only, new version for breaks. Queue growth: compare arrival to processing rate, then fix the bottleneck. Slow vendor: timeout, bulkhead, retry with jitter, breaker, own queue. RabbitMQ for tasks and routing, Kafka for replay and scale.

Next: Topic 15, Kafka Basics.

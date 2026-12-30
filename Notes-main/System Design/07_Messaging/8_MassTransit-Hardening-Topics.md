# MassTransit Hardening Topics (self-study list)

Status: to be covered later on my own. Basics (Outbox, Saga, Retry, `_error`) are already done, see notes 1-7.

---

## Topic 1: Inbox Pattern for side effects outside the DB (implement this)

**Scenario:** `NotificationService` consumes `CaseCreatedEvent` and sends an email.

```text
Broker delivers CaseCreatedEvent
   -> consumer sends email  (OK)
   -> consumer crashes / ack lost
Broker redelivers the same message
   -> consumer sends email AGAIN  (duplicate email)
```

**Why a business check is not enough:**
- A check like "does a record for this CaseId exist?" only protects data inside my DB.
- An email, SMS or vendor API call is outside the DB transaction, so no DB check can undo or detect it.
- Two copies arriving at the same time can both pass a check-then-act.

**Options to learn and compare:**

| Option | Idea |
|---|---|
| MassTransit Inbox | Store `MessageId + ConsumerId` in `InboxState`, skip if already processed |
| Idempotency key to vendor | Send a key (e.g. `CaseId`) so the vendor ignores the second call |
| Send via outbox | Consumer writes a "SendEmail" outbox message in the same DB transaction, a separate sender delivers it |
| Unique constraint | Backstop for DB side effects; treat duplicate-key as "already done" |

**To implement:**
- [x] Add EF DbContext + inbox/outbox tables to `NotificationService` (own `notification` schema)
- [x] Enable `UseEntityFrameworkOutbox` on the receive endpoint
- [x] Replay the same message, confirm handler runs once (done with a fixed `MessageId`)

DONE. Full notes: [43_Inbox-And-Idempotent-Consumers.md](43_Inbox-And-Idempotent-Consumers.md)

---

## Topic 2: Retry vs Delayed Redelivery

- Retry: immediate, in-memory, ms to seconds (already have).
- Delayed redelivery (`UseDelayedRedelivery`): re-queue after minutes or hours, for dependencies that recover slowly. Needs a delayed-message mechanism (scheduler or RabbitMQ delayed exchange).
- Order: retry first, then delayed redelivery, then `_error`.

## Topic 3: Ignore permanent errors

- Transient errors (timeout, deadlock, 503): retry.
- Permanent errors (validation, domain rule, bad data): never retry, go straight to `_error`.
- API to know: `r.Ignore<TException>()` inside `UseMessageRetry`.
- DONE (concept, notes only): [44_Retry-Ignore-Permanent-Errors.md](44_Retry-Ignore-Permanent-Errors.md)

## Topic 4: Circuit breaker

- When a dependency keeps failing, stop consuming for a cool-down period instead of hammering it.
- API to know: `UseCircuitBreaker`.

## Topic 5: Saga timeouts

- Business need: "if ID verification does not answer in 24h, fail the onboarding".
- API to know: `Schedule<TSaga, TTimeoutMessage>` in the state machine.
- Needs a scheduler (Quartz or RabbitMQ delayed exchange). Know the trade-off: Quartz is durable and cancellable, delayed exchange is simple but not cancellable.
- Rule: a scheduled message is a hint, the handler must re-check state.
- DONE (concept only, not coded): [45_Saga-Timeouts.md](45_Saga-Timeouts.md)

## Topic 6: Saga `Ignore` and unhandled events

- Event arrives in a state with no handler -> unhandled-event exception -> retry -> `_error`.
- Example: duplicate or late `IdVerificationCompleted` while saga is in `Screening`.
- Fix: `During(State, Ignore(Event))` or `DuringAny(Ignore(Event))`.
- DONE (concept only, not coded, look up the API when a real need comes):
  - "Handler" here = the `When(Event)` rule inside the saga's current state, not a consumer class. The message is delivered fine, but the saga has moved on, so its current state has no rule for it.
  - Causes: duplicate delivery, late event after the saga moved on (e.g. a timeout fired first), out-of-order event.
  - Idea to remember: a saga must tolerate duplicate and out-of-order events, so an event that no longer matters in the current state is ignored, not treated as a failure (otherwise it goes retry -> `_error` and adds noise).
  - Only the API names are MassTransit-specific: `UnhandledEventException`, `Ignore(...)`, `DuringAny(...)`.

```csharp
During(Screening,
    Ignore(IdVerificationCompleted));        // late/duplicate, state already moved on

DuringAny(Ignore(CustomerRegistered));       // ignore in every state
```

## Topic 7: `SetCompletedWhenFinalized()`

- Deletes the saga row when it reaches the Final state.
- Currently NOT used, so rows stay in the table (good for KYC audit/history).
- Decide: keep rows, or archive before delete.

## Topic 8: Test harness (optional)

- `ITestHarness`: in-memory bus to test consumers and sagas without RabbitMQ or SQL.
- Assert state transitions and sent/published messages.
- Nice to have in a real team, not needed for learning right now.

## Topic 9: Other small items

- `Fault<T>` consumer: react when a message ends in `_error` (e.g. mark case as ProcessingFailed).
- `_error` replay: move messages back to the main queue after a fix.
- `ConcurrentMessageLimit` / `PrefetchCount`: tune consumer throughput.
- Saga status endpoint: `GET /onboarding/{id}/status` reading saga state.

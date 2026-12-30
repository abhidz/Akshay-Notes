# Saga Timeouts (concept only)

Part of the hardening list, see [8_MassTransit-Hardening-Topics.md](8_MassTransit-Hardening-Topics.md) (Topic 5). Related: [6_Orchestration-Saga-Customer-Onboarding.md](6_Orchestration-Saga-Customer-Onboarding.md), [7_Saga-V0-Concepts-And-Philosophy.md](7_Saga-V0-Concepts-And-Philosophy.md). Notes only, not implemented. The MassTransit API below is a sketch to look up properly when a real need comes.

---

## 1. Problem: a saga that waits forever

The onboarding saga sends `VerifyCustomerIdsCommand`, moves to `VerifyingId` and waits for `IdVerificationCompleted`.

If the answer never comes (service down, vendor never replies, customer never uploads the document):

```text
Day 1:   saga in VerifyingId
Day 90:  saga in VerifyingId   <- stuck forever, row stays, customer never told
```

A saga only reacts to messages and has no clock. If no message arrives, nobody wakes it up.

Business rule: "If ID verification does not answer in 24h, fail the onboarding, close the account, notify the customer."

---

## 2. Idea: the saga schedules a message to itself

```text
t=0      enter VerifyingId, schedule "Timeout" message for t+24h
case A:  answer arrives at t+2h        -> move on, the timer is now irrelevant
case B:  no answer, timer fires t+24h  -> saga is still VerifyingId -> Rejected
```

The scheduled message is what wakes the saga. A scheduler holds it and delivers it at the right time.

---

## 3. Golden rule: a scheduled message is a hint, not a fact

The timer can fire when it no longer matters (the answer arrived, but the timer could not be cancelled). So the timeout handler must **re-check the state**:

```text
Timeout arrives:
  saga still in VerifyingId?  -> yes: fail the onboarding
  saga already in Screening/Approved/Rejected? -> ignore (use During(...) so only VerifyingId reacts)
```

Only `During(VerifyingId, When(Timeout)...)` handles it. In any other state it is an unhandled or ignored event (see Topic 6, `Ignore`).

---

## 4. Which scheduler? (the trade-off)

| Scheduler | How | Durable? | Cancellable? |
|---|---|---|---|
| Quartz | Separate scheduler service, jobs stored in DB | Yes (survives restarts) | Yes (`Unschedule`) |
| RabbitMQ delayed exchange (plugin) | Broker holds the delayed message | Mostly (broker-level) | **No** |
| In-memory | Process memory | **No** (lost on restart) | Yes, but only for tests |

- Delayed exchange: simple, no extra service, but you cannot cancel. So the timer always fires, and the state re-check in section 3 is mandatory.
- Quartz: more moving parts, but durable and cancellable.
- Never use the in-memory scheduler in production: a restart loses every pending timeout.

---

## 5. MassTransit API sketch (look up when needed)

```csharp
// state machine
public Schedule<OnboardingState, VerificationTimeoutExpired> VerificationTimeout { get; private set; } = null!;

Schedule(() => VerificationTimeout, x => x.VerificationTimeoutTokenId, s =>
{
    s.Delay = TimeSpan.FromHours(24);
    s.Received = r => r.CorrelateById(ctx => ctx.Message.CorrelationId);
});

Initially(
    When(CustomerRegistered)
        .Send(...VerifyCustomerIdsCommand...)
        .Schedule(VerificationTimeout, ctx => new VerificationTimeoutExpired { CorrelationId = ctx.Saga.CorrelationId })
        .TransitionTo(VerifyingId));

During(VerifyingId,
    When(IdVerificationCompleted)
        .Unschedule(VerificationTimeout)      // works with Quartz, no effect with delayed exchange
        ...,
    When(VerificationTimeout.Received)
        .Then(ctx => ctx.Saga.RejectionReason = "ID verification timed out")
        .TransitionTo(Rejected));
```

Also needed: a scheduler registered on the bus (`UseDelayedMessageScheduler()` for the RabbitMQ plugin, or Quartz).

---

## 6. Interview angle

"A saga only reacts to messages, so a missing reply would leave it stuck forever. I add a timeout: when the saga enters the waiting state it schedules a message to itself for the deadline. If the reply comes first the saga moves on; if the timer fires first it fails the step and compensates. A scheduled message is only a hint, so the timeout handler re-checks the saga's current state and ignores the timer if the saga already moved on. For the scheduler I weigh Quartz (durable, cancellable, extra service) against the RabbitMQ delayed exchange (simple, but cannot cancel)."

Follow-ups to expect:
- What if the timer fires after the answer arrived? (Re-check state, ignore.)
- Why not a cron job scanning the table? (It works, but you own the polling and locking; a scheduled message is event-driven and fits the saga.)
- What if the scheduler restarts? (Quartz persists jobs in DB; in-memory loses them.)

---

## Status

- [x] Concept covered
- [ ] Optional: add a 24h (or 30s for testing) `VerificationTimeout` to the Onboarding saga

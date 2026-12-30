# Orchestration Saga: Customer Onboarding

Status in this repo: **working end to end** (happy path + 2 fail paths). Timeouts, compensation and a status endpoint are still to do (section 11).

---

## 1. Business context

A new customer registers. Before the account can be used, the bank/platform must:

1. verify the customer's **ID documents**,
2. **screen** the customer against sanctions / watchlists (AML),
3. then **approve** (activate account) or **reject** (close account).

Each step is done by a **different service**, takes time, and can fail. Nobody may skip a step or do them in the wrong order. That is a compliance requirement, not a nice-to-have.

## 2. Problem statement

> One business process spans **several services**, each with its own data and its own pace. A single database transaction cannot cover them. How do we guarantee the process always ends in a **known final state** (Approved or Rejected), in the **right order**, and that we can always **see where a customer is stuck**?

What goes wrong without a coordinator:

| Problem | Example |
|---|---|
| Steps run out of order | Account activated before screening finished |
| Process silently stops | ID check done, screening never started, nobody notices |
| No single place to look | "Where is customer X?" needs searching 4 service logs |
| Rules scattered | "Screening hit means reject" is hidden inside 3 services |

## 3. Orchestration vs Choreography

Two ways to coordinate services over messages.

| | Choreography | Orchestration (what we chose) |
|---|---|---|
| Who decides the next step? | Every service reacts to events from others | **One coordinator (the saga)** |
| Flow lives in | Spread across many services | **One state machine** |
| Services know about each other? | Yes (indirectly, through events) | **No**, they only know their own command |
| Seeing the whole flow | Hard, reconstruct from logs | Easy, read one class / one DB row |
| Adding a step | Touch several services | Change the state machine |
| Failure handling / timeouts | Hard, no one owns it | One place owns it |
| Risk | Hidden cyclic dependencies | Coordinator becomes a bottleneck / too smart |

Choreography (services chain through events, no owner):

```text
Customer --event--> Verification --event--> Screening --event--> Customer activates
```

Orchestration (the saga owns the order):

```text
              +--command--> Verification
              |                  |
              |<-----event-------+
              |
   Saga ------+--command--> Screening
              |                  |
              |<-----event-------+
              |
              +--command--> Customer (activate or close)
```

## 4. Why orchestration for onboarding

- The process is **strictly ordered** and has a **business meaning per state** (VerifyingId, Screening, Approved, Rejected).
- It is **compliance-sensitive**: we must prove what happened and when. The saga row is that proof.
- It has **failure branches** and later **timeouts and compensation**. These need one owner.
- Rule of thumb used here: **choreography for "tell the world something happened" (e.g. case created), orchestration for "run this multi-step process to the end".**

The existing case flow (`CaseCreatedEvent`, `StartScreeningCommand`) is deliberately **left as choreography** and untouched. It stays as a reference for plain commands, events and retry.

## 5. The services involved and what each does

Shared contracts live in `EC.Message` (commands and events only, no logic).

| Service (host) | Role | Consumes | Publishes |
|---|---|---|---|
| **Onboarding Saga** (`EC.OnboardingService`) | The coordinator. Holds state, decides next step. Own DB `EC_Onboarding_DB`. | `CustomerRegistered`, `IdVerificationCompleted`, `CustomerScreeningCompleted` | Sends commands, publishes `CustomerOnboardingApproved/Rejected` |
| **Onboarding Participants** (`EC.OnboardingParticipants`) | Fake **Verification** and **Customer** services (one host for the POC) | `VerifyCustomerIdsCommand`, `ActivateCustomerAccountCommand`, `CloseCustomerAccountCommand` | `IdVerificationCompleted` |
| **Screening Service** (`EC.ScreeningService`) | Screening checks. Also hosts the old `StartScreeningCommandHandler`. | `ScreenCustomerCommand` | `CustomerScreeningCompleted` |
| `EC.Message` | Contracts shared by all | n/a | n/a |

Key rule: **participants never know the saga exists.** They get a command, do work, publish a result with a `CorrelationId`. The saga is the only one that knows the order.

Commands go with `Send` (one owner, a queue). Events go with `Publish` (many possible listeners, an exchange).

### Messages

| Type | Name | Sent by -> to |
|---|---|---|
| Event | `CustomerRegistered` | dev trigger (later: Customer module) -> saga |
| Command | `VerifyCustomerIdsCommand` | saga -> `EC.VerificationService` |
| Event | `IdVerificationCompleted` (Verified / Rejected / Inconclusive) | Verification -> saga |
| Command | `ScreenCustomerCommand` | saga -> `EC.ScreeningService` |
| Event | `CustomerScreeningCompleted` (Clear / PotentialMatch / ConfirmedHit) | Screening -> saga |
| Command | `ActivateCustomerAccountCommand` | saga -> `EC.CustomerService` |
| Command | `CloseCustomerAccountCommand` (+ Reason) | saga -> `EC.CustomerService` |
| Event | `CustomerOnboardingApproved` / `CustomerOnboardingRejected` | saga -> anyone interested |

## 6. Flow diagrams

### 6.1 State machine

```text
Start
  |  CustomerRegistered -> send VerifyCustomerIds
  v
VerifyingId
  |-- ID Verified ------------> send ScreenCustomer
  |                                  v
  |                              Screening
  |                                |-- Clear -> send ActivateAccount, publish Approved --> Approved
  |                                |-- Hit ---> send CloseAccount, publish Rejected -----> Rejected
  |
  |-- ID not verified --------> send CloseAccount, publish Rejected --------------------> Rejected
```

`Approved` and `Rejected` are **real states, not `Final`**, so the row stays and a status endpoint can answer later.

### 6.2 Happy path (sequence)

```text
1. Trigger       -> Saga          : CustomerRegistered
2. Saga          -> Verification  : VerifyCustomerIdsCommand
3. Verification  -> Saga          : IdVerificationCompleted (Verified)
4. Saga          -> Screening     : ScreenCustomerCommand
5. Screening     -> Saga          : CustomerScreeningCompleted (Clear)
6. Saga          -> Customer      : ActivateCustomerAccountCommand
7. Saga          -> itself        : state = Approved, publish CustomerOnboardingApproved
```

### 6.3 Fail paths

Fail path 1, ID rejected:

```text
1. Saga          -> Verification  : VerifyCustomerIdsCommand
2. Verification  -> Saga          : IdVerificationCompleted (Rejected)
3. Saga          -> Customer      : CloseCustomerAccountCommand (reason: ID verification failed)
4. Saga          -> itself        : state = Rejected, publish CustomerOnboardingRejected
```

Fail path 2, screening hit (ID was ok, so screening ran):

```text
1. Saga          -> Screening     : ScreenCustomerCommand
2. Screening     -> Saga          : CustomerScreeningCompleted (ConfirmedHit)
3. Saga          -> Customer      : CloseCustomerAccountCommand (reason: Screening hit)
4. Saga          -> itself        : state = Rejected, publish CustomerOnboardingRejected
```

### 6.4 Who does what, and who decides the next step

A command does **one job only**. `VerifyCustomerIdsCommand` only verifies the ID. It never triggers Activate or Close. After every step the participant reports back with an event, and **only the saga decides the next action**.

```text
Trigger
  |  CustomerRegistered
  v
SAGA (EC.OnboardingService)
  |
  |  1. sends VerifyCustomerIdsCommand
  v
PARTICIPANTS (Verification part)
  |  checks the ID, then reports back:
  |  IdVerificationCompleted (Verified or Rejected)
  v
SAGA decides
  |
  |-- Rejected ---------------------------------------------+
  |                                                          |
  |-- Verified                                               |
  |     |  2. sends ScreenCustomerCommand                    |
  |     v                                                    |
  |   SCREENING SERVICE                                      |
  |     |  checks the lists, then reports back:              |
  |     |  CustomerScreeningCompleted (Clear or Hit)         |
  |     v                                                    |
  |   SAGA decides                                           |
  |     |                                                    |
  |     |-- Clear --> 3a. sends ActivateCustomerAccountCommand
  |     |               (Customer part) --> state = Approved |
  |     |                                                    |
  |     |-- Hit -----+                                       |
  |                  |                                       |
  v                  v                                       v
  +--------> 3b. sends CloseCustomerAccountCommand (Customer part)
                     --> state = Rejected
```

| Who | Gets | Does | Reports back |
|---|---|---|---|
| Participants (Verification) | `VerifyCustomerIdsCommand` | Checks the ID | `IdVerificationCompleted` |
| Screening Service | `ScreenCustomerCommand` | Checks the sanctions list | `CustomerScreeningCompleted` |
| Participants (Customer) | `ActivateCustomerAccountCommand` or `CloseCustomerAccountCommand` | Activates or closes the account | Nothing |

Only the saga knows the order and the rules: ID rejected means close, screening hit means close, clear means activate. Participants never see each other's commands.

## 7. How it is built (code and links)

| Piece | What it is | Link |
|---|---|---|
| Contracts | Commands and events (`public`, correct namespaces) | [Commands](../../../CoreApplication/EC.Message/Commands/) and [Events](../../../CoreApplication/EC.Message/Events/) |
| Saga state | One DB row per customer | [OnboardingState.cs](../../../Onboarding/EC.OnboardingService/EC.OnboardingService/OnboardingState.cs) |
| State machine | The flow and the rules | [OnboardingStateMachine.cs](../../../Onboarding/EC.OnboardingService/EC.OnboardingService/OnboardingStateMachine.cs) |
| EF mapping | Column rules (state length, RowVersion) | [OnboardingStateMap.cs](../../../Onboarding/EC.OnboardingService/EC.OnboardingService/OnboardingStateMap.cs) |
| DbContext | Saga + inbox/outbox tables | [OnboardingDbContext.cs](../../../Onboarding/EC.OnboardingService/EC.OnboardingService/OnboardingDbContext.cs) |
| Wiring | Queues, saga repository, outbox, retry | [ServiceRegistration.cs](../../../Onboarding/EC.OnboardingService/EC.OnboardingService/ServiceRegistration.cs) |
| Verification + Customer participants | Fake handlers with simulated delay | [Handler folder](../../../OnboardingParticipants/EC.OnboardingParticipants/EC.OnboardingParticipants/Handler/) |
| Screening participant | Fake screening rule | [ScreenCustomerCommandHandler.cs](../../../ScreeningService/EC.ScreeningService/EC.ScreeningService/Handlers/ScreenCustomerCommandHandler.cs) |
| Dev trigger | Publishes `CustomerRegistered` on keypress (temporary) | [Worker.cs](../../../OnboardingParticipants/EC.OnboardingParticipants/EC.OnboardingParticipants/Worker.cs) |

### 7.1 Saga state (flat, only process data)

```csharp
public class OnboardingState : SagaStateMachineInstance
{
    public Guid CorrelationId { get; set; }          // = CustomerId
    public string CurrentState { get; set; } = null!; // stored as text: "Screening", not 2
    public IdVerificationOutcome? IdVerificationOutcome { get; set; }
    public ScreeningOutcome? ScreeningOutcome { get; set; }
    public string? RejectionReason { get; set; }
    public DateTime CreatedAtUtc { get; set; }
    public DateTime UpdatedAtUtc { get; set; }
    public byte[] RowVersion { get; set; } = null!;   // optimistic concurrency
}
```

The saga holds **only process state and routing**, never customer business data.

### 7.2 State machine (one transition, shortened)

```csharp
During(VerifyingId,
    When(IdVerificationCompleted, ctx => ctx.Message.Outcome == IdVerificationOutcome.Verified)
        .Then(ctx => ctx.Saga.IdVerificationOutcome = ctx.Message.Outcome)
        .Send(ctx => new ScreenCustomerCommand { CustomerId = ctx.Saga.CorrelationId,
                                                 CorrelationId = ctx.Saga.CorrelationId })
        .TransitionTo(Screening),

    When(IdVerificationCompleted, ctx => ctx.Message.Outcome != IdVerificationOutcome.Verified)
        .Then(ctx => ctx.Saga.RejectionReason = "ID verification failed")
        .Send(ctx => new CloseCustomerAccountCommand { /* ... */ })
        .Publish(ctx => new CustomerOnboardingRejected { /* ... */ })
        .TransitionTo(Rejected));
```

### 7.3 Wiring (what makes it production-grade)

```csharp
EndpointConvention.Map<VerifyCustomerIdsCommand>(new Uri("queue:EC.VerificationService"));
// ... one mapping per command

x.AddSagaStateMachine<OnboardingStateMachine, OnboardingState>()
    .EntityFrameworkRepository(r =>
    {
        r.ConcurrencyMode = ConcurrencyMode.Optimistic;   // RowVersion
        r.ExistingDbContext<OnboardingDbContext>();
    });

x.AddEntityFrameworkOutbox<OnboardingDbContext>(o => o.UseSqlServer());
x.AddConfigureEndpointsCallback((context, name, cfg) =>
    cfg.UseEntityFrameworkOutbox<OnboardingDbContext>(context));   // outbox on the saga endpoint

// in UsingRabbitMq:
cfg.UseMessageRetry(r => r.Intervals(100, 500, 1000));
cfg.ConfigureEndpoints(context);
```

## 8. Why these design choices

| Choice | Why |
|---|---|
| `CorrelationId` = `CustomerId` | One saga per customer, easy to find, a duplicate `CustomerRegistered` cannot start a second saga |
| Saga has its **own DB** | A service owns its data. Saga state is not mixed into the core DB. |
| **Outbox** on the saga | State change and outgoing commands commit together. No "state saved but command lost" and no "command sent but state not saved". |
| **Optimistic concurrency** (`RowVersion`) | Two messages for the same customer at once cannot overwrite each other silently |
| `Send` for commands, `Publish` for events | A command has one owner. An event has many possible listeners. |
| Participants unaware of saga | Replace or scale a participant without touching the saga |
| State stored as **text** | The DB row is readable by humans and support |
| Approved/Rejected are real states | Status can be queried after the end |
| Simplified to 3 steps | Learn the pattern first. Risk score and manual review can be added later as new states. |

## 9. Problems we hit and how they were fixed

| Problem | Cause | Fix |
|---|---|---|
| `UnhandledEventException`: screening result arrived while still `VerifyingId` | Reply came before the saga's first transaction was committed | Retry + outbox (below) |
| Customers stuck in `VerifyingId` forever | `IdVerificationCompleted` arrived before the saga row existed, MassTransit **silently discards** this by default | `.OnMissingInstance(m => m.Fault())` turns it into an error so the retry re-delivers it |
| `R-RETRY ... saga instance not found` on every customer | Outbox was not applied to the saga's endpoint, so the command was sent before commit | `AddConfigureEndpointsCallback` with `UseEntityFrameworkOutbox` |
| Warning `Savepoints disabled because MARS enabled` | `MultipleActiveResultSets=true` copied into the connection string | Removed MARS from the Onboarding connection string |
| Screening always returned a hit | `new Random(10).Next()` has a fixed seed | Deterministic fake rule (Guid starts with `f`) |
| Wrong queue/exchange names | Command in `Events/` folder, event in `Commands/` folder (MassTransit topology comes from the **namespace**) | Moved files and namespaces |

Lesson: **messages are asynchronous and fast, so "event arrives before the state is saved" is normal, not rare.** Retry plus outbox is the standard defence.

## 10. How to run and test

Start order matters (the saga creates its queue and bindings first):

1. `EC.OnboardingService` (saga)
2. `EC.ScreeningService`
3. `EC.OnboardingParticipants` (shows a numbered test menu, choose 1 to 5)

RabbitMQ and SQL LocalDB must be running. Not needed: `EC.Api`, Case Investigation, Notification.

Each menu choice sends `CustomerRegistered` with a **hardcoded Guid**. The fake handlers look at the **first character of the Guid**:

| Menu | Scenario | Guid starts with | Handler rule | Result |
|---|---|---|---|---|
| 1 | Happy path | `a` | Verified, then Clear | Approved |
| 2 | ID rejected | `e` | Verification returns Rejected, screening skipped | Rejected |
| 3 | ID inconclusive | `d` | Verification returns Inconclusive | Rejected |
| 4 | Screening potential match | `b` | Screening returns PotentialMatch | Rejected |
| 5 | Screening confirmed hit | `f` | Screening returns ConfirmedHit | Rejected |

Because the Guids are fixed, running the same choice twice does nothing (the saga row already exists in a final state). To rerun: `DELETE FROM OnboardingState WHERE CorrelationId = '<guid>';` or `DELETE FROM OnboardingState;`.

Check the result: `SELECT CorrelationId, CurrentState, IdVerificationOutcome, ScreeningOutcome FROM OnboardingState;`
Outcome codes: ID `1` Verified, `2` Rejected, `3` Inconclusive. Screening `1` Clear, `2` PotentialMatch, `3` ConfirmedHit.

## 11. What this covers and what is next

Covered so far:

- Orchestration saga with persisted state (EF + SQL Server)
- Happy path and two fail paths
- Transactional outbox on the saga, optimistic concurrency
- Retry for early / out-of-order messages
- Fault on missing saga instance

Still to do (roadmap):

| Step | Topic |
|---|---|
| 7 | Duplicate and late events: design in section 11.2 |
| 8 | Timeouts: design in section 11.1 |
| 9 | Compensation: undo earlier steps on a later failure |
| 10 | Status endpoint ("where is customer X?") and tests: test design in section 11.3 |
| later | Real publisher of `CustomerRegistered` from the Customer module instead of the dev trigger |

Open decision: MassTransit v9+ is commercial, v8 is Apache-2.0. Decide before production.

### 11.1 Timeouts (design only, not implemented)

**Problem.** If Screening never replies (service down, message lost), the saga stays in `Screening` forever. Nobody is told, the customer is never approved or rejected.

**Idea.** When the saga enters `Screening`, it asks a scheduler to deliver a `ScreeningTimeout` message to itself after N minutes. Two outcomes:

```text
enter Screening
  |  schedule ScreeningTimeout in 10 minutes (store the token id in the saga row)
  v
Screening
  |-- real result arrives first --> cancel (Unschedule) the timer, continue as normal
  |-- timer fires first ----------> send CloseAccount, publish Rejected (reason: Screening timed out), state = Rejected
```

**Pieces needed.**

| Piece | Change |
|---|---|
| `EC.Message` or saga project | New message `ScreeningTimeout` (only the saga uses it) |
| `OnboardingState` | New column `Guid? ScreeningTimeoutTokenId` (needs a migration) |
| State machine | A `Schedule`, scheduled on entering `Screening`, unscheduled when the result arrives, plus a handler for the timeout |
| Host | A message scheduler (see below) |
| Test menu | Scenario 6: Screening never replies (a Guid prefix that makes the handler skip the reply) |

**Sketch (for reference).**

```csharp
public Schedule<OnboardingState, ScreeningTimeout> ScreeningTimeoutSchedule { get; private set; } = null!;

// in the constructor
Schedule(() => ScreeningTimeoutSchedule, x => x.ScreeningTimeoutTokenId, s =>
{
    s.Delay = TimeSpan.FromMinutes(10);   // seconds in a demo
    s.Received = r => r.CorrelateById(c => c.Message.CorrelationId);
});

// on entering Screening: .Schedule(ScreeningTimeoutSchedule, ctx => new ScreeningTimeout { CorrelationId = ctx.Saga.CorrelationId })
// when the result arrives: .Unschedule(ScreeningTimeoutSchedule)
// During(Screening, When(ScreeningTimeoutSchedule.Received) ... send Close, publish Rejected, TransitionTo(Rejected))
```

**Scheduler options.**

| Option | Pros | Cons |
|---|---|---|
| RabbitMQ delayed-message plugin (`UseDelayedMessageScheduler`) | Timers live in the broker | Plugin must be enabled on RabbitMQ |
| In-memory Quartz scheduler (package `MassTransit.Quartz`, `UseInMemoryScheduler`) | No broker setup, good for learning | Timers are lost if the saga host restarts. Not verified against MassTransit 9.2.3, check the package first |
| Persistent Quartz (SQL store) | Timers survive restarts | More setup |

Why it matters in production: every state that waits for another service needs an exit. A saga without timeouts is a leak of stuck customers.

### 11.2 Duplicate and late events (design only, not implemented)

**Problem.** Messages can arrive twice or after the saga has moved on. Examples: a second `CustomerRegistered`, or a screening result after the customer is already `Rejected`. Today MassTransit treats an event with no handler in the current state as unhandled, which can fault or be skipped.

**Idea.** State clearly which events are harmless in which state and ignore them.

| State | Event | What to do |
|---|---|---|
| VerifyingId, Screening, Approved, Rejected | `CustomerRegistered` (duplicate) | Ignore |
| Screening, Approved, Rejected | `IdVerificationCompleted` (late or duplicate) | Ignore |
| Approved, Rejected | `CustomerScreeningCompleted` (late or duplicate) | Ignore |
| VerifyingId | `CustomerScreeningCompleted` | Do NOT ignore: it is an early event, keep the fault and retry |

Sketch:

```csharp
DuringAny(
    Ignore(CustomerRegistered));   // or per state: During(Approved, Rejected, Ignore(CustomerScreeningCompleted))
```

**Error queue.** After retries are exhausted MassTransit moves the message to `<queue>_error` (with the exception in headers). Unhandled events for a state go to `<queue>_skipped`. In the RabbitMQ management UI: inspect the message, fix the cause, then move it back to the original queue (shovel or move messages). Rule: never delete error messages without looking at why.

Test ideas: send menu choice 1 twice without deleting the row (duplicate), and a screening result for a customer that is already `Rejected` (late).

### 11.3 Test with the harness (design only, not implemented)

**Idea.** Test the state machine in memory, without RabbitMQ or SQL, with `MassTransit.Testing`.

```text
start in-memory test harness with the saga
  |  publish CustomerRegistered
  v
assert saga exists and state = VerifyingId
  |  publish IdVerificationCompleted (Verified)
  v
assert state = Screening
  |  publish CustomerScreeningCompleted (Clear)
  v
assert state = Approved, and CustomerOnboardingApproved was published
```

One happy-path test is enough to learn the pattern. Add one test per fail path later. Fast, runs in CI, no infrastructure.

## 12. Key points to remember

1. **Orchestration = one coordinator owns the order.** Choreography = everyone reacts. Pick orchestration when order, failure and visibility matter.
2. The saga is **state + routing only**. No business logic, no business data.
3. Participants take a **command** and return an **event with CorrelationId**. They never know the saga.
4. **Commands are sent (queue), events are published (exchange).**
5. `CorrelationId` ties every message to one saga row. It is the customer id here.
6. **Outbox + saga** = state and outgoing messages are atomic.
7. **Optimistic concurrency** (`RowVersion`) protects against two messages at once.
8. Messages can arrive **early, late, twice or never**. Retry, ignore rules, timeouts and the error queue are what make a saga production-grade.
9. A saga row is **proof for audit**: what happened, when, why rejected.
10. Keep the saga **simple**. Every new state is a new failure mode to handle.

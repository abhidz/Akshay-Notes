# Saga V0: Concepts, Philosophy and Thought Process

Purpose: clear the doubts after building the onboarding saga. This note is about **why and when**, not syntax. For the code and the demo, see [6_Orchestration-Saga-Customer-Onboarding.md](6_Orchestration-Saga-Customer-Onboarding.md).

---

## 1. TLDR

- A saga is for a **long-running business process that spans several services**. One DB transaction cannot cover it, so we use **local transactions + messages + compensation**.
- There are two styles: **choreography** (services react to each other's events, no owner) and **orchestration** (one coordinator owns the flow).
- **Neither style gives automatic rollback.** You write the compensation logic yourself in both.
- **Orchestration gives structure**: central flow, persisted state, correlation, timeouts, visibility. The undo action is still your code.
- Not being able to write a saga from memory is **normal**. Learn the concepts, look up the syntax.

## 2. What a saga solves

```text
A -> B -> C      each step is a different service, with its own DB and its own pace
```

There is no distributed transaction across A, B and C. So:

1. Each service commits its own **local** transaction.
2. It tells the next one with a message.
3. If a later step fails, earlier steps are **undone with a new action** (compensation). There is no real rollback.

### 2.1 "One DB transaction cannot cover it": what it means

Each service owns its own database. A single transaction cannot span them (or it would need slow, fragile distributed transactions such as 2PC/MSDTC).

```text
Service A  -> DB A      (own local transaction)
Service B  -> DB B      (own local transaction)
Service C  -> DB C      (own local transaction)
Saga       -> DB Z      (own local transaction, saga state only)
```

Is "a new DB Z that manages the states of all the DBs" correct? **Partly.**

| Statement | Correct? | Detail |
|---|---|---|
| Services A, B, C each have their own DB | Yes | Database-per-service, no shared transaction |
| Orchestration saga has its own DB Z | Yes | In our repo: `EC_Onboarding_DB` |
| Z manages the states of A, B, C DBs | **No** | Z never reads or writes DB A, B or C. It stores only **process state** |

What DB Z actually stores (one row per saga instance):

- `CorrelationId` (e.g. the customer id)
- `CurrentState` (VerifyingId, Screening, Approved, Rejected)
- Outcome of each step (`IdVerificationOutcome`, `ScreeningOutcome`)
- Reason, timestamps, `RowVersion`

What DB Z does **not** store: customer data, documents, screening details, anything owned by A, B or C.

Each service still updates its own DB only. The saga learns the result through messages and records "step X finished with outcome Y" in Z.

```text
Saga --command--> Service B --> writes DB B --> event "done" --> Saga updates its row in DB Z
```

Consequences:

- DB Z is the saga's own memory of **where the process is**, not a master copy of the data.
- Z is not a transaction across A, B, C. Consistency across them is **eventual**, driven by messages and compensation.
- Z and the outgoing messages are kept consistent with each other by the **outbox** (state saved and command sent together).
- Choreography has **no** DB Z. Each service only knows its own state, which is why the overall status is hard to see.

## 3. Choreography vs Orchestration

| | Choreography | Orchestration |
|---|---|---|
| Who decides the next step | Each service reacts to events from others | The saga (state machine) |
| Where the flow lives | Spread across services | One class / one state machine |
| Who decides to compensate | Each service on its own | The saga |
| **Who writes the undo logic** | **You** | **You** |
| Visibility | Hard, trace across logs | Easy, read one saga row |
| State, correlation, timeouts | You build it | Framework provides it |
| Best for | 2 to 3 simple steps | Many steps, branching, timeouts, compliance |
| Main risk | Hidden cyclic dependencies | Coordinator becomes too smart / a bottleneck |

```text
Choreography:  A --event--> B --event--> C       (no owner)

Orchestration:        +--command--> A
                      |<--event-----+
              Saga ---+--command--> B
                      |<--event-----+
                      +--command--> C
```

### 3.1 IMPORTANT: choreography has no Z

> **Choreography has no central saga DB (no Z). That is why the overall status is hard to see.**

```text
Choreography:   A -> DB A     B -> DB B     C -> DB C        (no Z)
                Each service only knows its own state.
                Nobody stores "where is the whole process?".

Orchestration:  A -> DB A     B -> DB B     C -> DB C
                Saga -> DB Z  (one row: current state + outcome of each step)
```

| Question | Choreography | Orchestration |
|---|---|---|
| "Where is customer X right now?" | Query A, B and C and their logs, then piece it together | One query on DB Z |
| "Is the process stuck?" | Nobody owns the answer | The saga row shows the state and age |
| "Who handles a timeout?" | Nobody, unless every service builds it | The saga (schedule a timeout) |
| Overall final status | Not stored anywhere | Stored (Approved / Rejected) |

This is the main practical reason to pick orchestration for long, important or compliance-sensitive processes.

## 4. Compensation: the key point of confusion

Flow `A -> B -> C`. If B fails, A has already committed. Someone must undo A.

- **Choreography:** B publishes `BFailed`. Service A listens and undoes its own work. You write that handler.
- **Orchestration:** the saga receives `BFailed`, then sends `UndoA` to service A. Service A handles `UndoA`. You write both the saga rule and the A handler.

In both cases **what "undo" means is your decision**: refund, cancel, delete, mark as rejected, or do nothing and alert a human. The framework never knows how to undo your business step.

```text
Orchestration compensation, simplified:

During(AwaitingB,
    When(BFailed)
        .Send(UndoA)              // you decide what undo means
        .TransitionTo(Failed));   // state is saved, visible later
```

Rules of thumb:

- Compensation is a **new forward action**, not a database rollback.
- Compensation must be **idempotent** (it can be delivered twice).
- Compensation can fail too. Then retry, dead-letter queue, or manual intervention.
- Some steps cannot be undone (email sent, money wired). Design the order so that **irreversible steps come last**.

## 5. What orchestration really gives you

It is more than visibility. It gives **structure and control** for where and how compensation runs.

| Gives you | Meaning |
|---|---|
| Central flow | Success and failure paths declared in one place |
| Correlation | Every message is matched to the right saga instance (`CorrelationId`) |
| Persisted state | Survives restarts, stored in a DB row. Current state + outcome of each step |
| Visibility | "Where is customer X?" is one query |
| Timeouts / scheduling | If a service never replies, the saga can detect it and compensate |
| Integrated plumbing | Retry, outbox, optimistic concurrency work with the saga persistence |

Does **not** give you: automatic undo, business rules, or exactly-once delivery.

### 5.1 Can you do orchestration without a framework (no MassTransit)?

Yes, it is possible. The idea itself is small: **a DB row with the current state, and a handler that checks the state, moves it, and sends the next command.** The hard part is not the state machine, it is the **reliability around it**.

```csharp
public async Task Handle(IdVerified e)
{
    var saga = await db.Sagas.FindAsync(e.CustomerId);      // the row: Id, State, step results, RowVersion
    if (saga.State != "VerifyingId") return;                // late or duplicate event: ignore (idempotent)

    saga.State = "Screening";
    outbox.Add(new ScreenCustomerCommand(e.CustomerId));    // saved in the SAME transaction as the state change
    await db.SaveChangesAsync();                            // RowVersion check = optimistic concurrency
}
```

What a framework does for you, and what you must build by hand:

| Need | By hand |
| --- | --- |
| Saga state table | EF entity and migration |
| Match each event to the right instance | Find by `CorrelationId` in every handler |
| State change and "send next command" must be atomic | Your own outbox (note 2) |
| Redelivered or duplicate events | Check state first, ignore (or an inbox) |
| Two events for the same saga at the same time | `RowVersion` optimistic concurrency (note 5 in `Data/`) and retry on conflict |
| Timeouts ("no reply in 24 h") | A scheduler or a hosted service scanning for overdue sagas |
| Retry, error queue | Your own, or the broker's |
| Compensation | Your own business code (a framework never does this either) |
| "Where is customer X?" | One query on the state table (same as with a framework) |

**Verdict:**
- **1 or 2 simple sagas, few steps:** hand-written is fine, and it is easy to read (a switch on the state).
- **Many sagas, timeouts, concurrency, retries:** you end up rebuilding a framework. Use one: MassTransit state machines, NServiceBus, Temporal, Azure Durable Functions, AWS Step Functions.
- **Choreography without a framework** is actually the easier one to write (just event handlers), but the flow is harder to see and debug.

One line: **orchestration = a state table + a switch statement. The framework earns its place with atomic send, idempotency, concurrency and timeouts.**

### 5.2 The "frameworks" are two different kinds of tool

All of them can run a saga or workflow, but only the first two are messaging frameworks.

| Group | Tools | What it is |
| --- | --- | --- |
| Messaging frameworks | MassTransit, NServiceBus | A library inside your app, sitting on a broker (RabbitMQ, Azure Service Bus). Consumers, retry, outbox and sagas are features of it |
| Workflow engines (durable execution) | Temporal, Azure Durable Functions, AWS Step Functions | Built only for workflows. They store each workflow's progress and resume it after a crash, no broker needed for the flow |

| Tool | Where it runs | You define the flow in | Needs a broker? |
| --- | --- | --- | --- |
| MassTransit | Inside your .NET app | C# state machine class | Yes |
| NServiceBus | Inside your .NET app | C# saga class | Yes (commercial) |
| Temporal | Temporal server (self-hosted or cloud) plus your workers | Normal code (C#, Java, Go...), like a long-running function | No |
| Azure Durable Functions | Azure Functions | Code (an orchestrator function that awaits steps) | No (Azure Storage) |
| AWS Step Functions | Managed by AWS | A JSON diagram of states, not code | No |

Licensing changes over time (NServiceBus is commercial, MassTransit's licensing has been changing in newer versions): check the current terms before choosing.

How to choose:
- **.NET with RabbitMQ already (our EC project):** MassTransit. Outbox and retry are already there, the saga is one more feature.
- **Fully on Azure:** Durable Functions. **Fully on AWS:** Step Functions.
- **Long-running business workflows across many services and languages**, where the workflow itself must be durable: Temporal.

Workflow engines move "state table plus reliability" out of your code and into the product. With a messaging framework you still own the database table, and the framework helps you manage it.

## 6. What our onboarding saga does (recap)

```text
CustomerRegistered -> VerifyingId -> Screening -> Approved
                          |              |
                          +-> Rejected <-+
```

- Steps: verify ID, screen (AML), then activate or close the account.
- The only "compensation" today is `CloseCustomerAccountCommand` on a rejection. It is a **business decision**, not a framework feature.
- Participants never know the saga exists. They get a command and report back with an event.
- Approved and Rejected are real states, so the row stays and can be queried.

## 7. Concepts to explain without code

| Concept | One-line answer |
|---|---|
| Why a saga | No distributed transaction, so local transactions + compensation |
| Choreography vs orchestration | No owner vs a coordinator. Pick by number of steps and need for visibility |
| Correlation ID | Maps every message to one saga instance |
| Persisted state | Survives restarts, stored in the DB |
| Compensation | A new action that undoes an earlier step. You write it |
| Idempotency | Messages can arrive twice, handlers must be safe to repeat |
| Timeouts | Every waiting state needs an exit, otherwise stuck sagas leak |
| Outbox | State change and message publish commit together |
| Out-of-order events | Events can arrive before the saga row exists. Retry + outbox |
| Concurrency | Two messages for one saga at once. Optimistic lock with `RowVersion` |

## 8. Edge cases to look up when needed (not to memorise)

- Out-of-order and duplicate events (design in note 6, section 11.2)
- Timeouts and stuck sagas (design in note 6, section 11.1)
- Failed compensation (retry, dead letter, manual fix)
- Saga state versioning when the state class changes
- Parallel steps (fork and join)
- Cancelling a saga while it is running

## 9. How much to learn: decision

**Do not memorise saga syntax. Move to the next topic.**

Why:

- It is boilerplate-heavy and configuration-driven. Experienced engineers also copy from docs or a reference project.
- Interviews and real work test whether you understand the **concepts and trade-offs**, not whether you can recite the API.
- Syntax comes back quickly when you reopen your own working code.

Minimum bar before moving on:

1. Re-read note 6.
2. Draw the happy path and the failure/compensation path from memory.
3. Explain every row of the table in section 7.

## 10. Self-check questions

1. Why can't we use one DB transaction across services?
2. In `A -> B -> C`, B fails. Who undoes A in choreography? In orchestration?
3. What does orchestration give you that choreography does not?
4. Why must compensation be idempotent?
5. What happens to a saga if Screening never replies?
6. Why are Approved and Rejected real states instead of `Final`?
7. When would you pick choreography over orchestration?

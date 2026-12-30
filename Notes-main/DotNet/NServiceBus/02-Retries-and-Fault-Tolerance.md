# 🔁 NServiceBus — Retries & Fault Tolerance

> *"If a database is deadlocked or a web service is down, do we lose data, or can we recover?"*
> NServiceBus wraps each handler in **try/catch + transaction**, so **only one of two things can happen**:

| Outcome | What happens |
|---------|--------------|
| **1. Success** | All DB calls succeed, outgoing messages dispatched, incoming message **removed from queue** |
| **2. Failure** | All DB transactions **rolled back**, any `Send()`/`Publish()` **cancelled**, incoming message **stays in the queue** to retry |

---

## 1️⃣ Three categories of exceptions

| Category | Description | Example | Handled by |
|----------|-------------|---------|------------|
| **Transient** | If **immediately retried**, likely succeeds | **Deadlock**: two threads lock the same row; SQL: *"was deadlocked… chosen as deadlock victim. Rerun the transaction."* | **Immediate retries** |
| **Semi-transient** | Persist for a limited time, resolve themselves **fairly quickly** | A web service that **goes down intermittently**, overloaded DB | **Delayed retries** |
| **Systemic** | **Fail every time** with the same input — bugs | `NullReferenceException`, `ArgumentException`, divide by zero | **Error queue** (developer must look) |

> **Poison messages** = messages that **can't be processed under any circumstances**. They must be **moved aside** or they **clog the queue** and block valid messages.

---

## 2️⃣ The retry pipeline

```
Message fails
   ├─▶ Immediate retries  (default: up to 5 times, right away)        ← transient
   ├─▶ Delayed retries    (retry after seconds → minutes)             ← semi-transient
   └─▶ Still failing → moved to ERROR QUEUE                           ← systemic
```
- Default: **5 immediate retries**. If a handler still throws after **5 consecutive attempts**, it's clearly **not transient**.
- The **error queue** message **contains exception details and stack trace** — *no need to go through logs*.

---

## 3️⃣ Replay ♻️

> **Replaying** = sending a message **back to its original queue** to retry processing **after the underlying issue is fixed**.

### New release contains a bug?
Many errors may flood the error queue at once. → **Roll back to the old version of the endpoint**, then **replay** messages through proven code. Then troubleshoot properly before redeploying.

---

## 4️⃣ Related good practices
- Keep handlers **idempotent** (messages can be delivered more than once — *at-least-once*).
- **Separate concerns** into separate handlers (single responsibility): e.g. `OrderPlaced` → **publish** and let others subscribe ("Simply publish `OrderPlaced` and all other components subscribed take care of their own concerns").
- Don't assume time is constant / prod performs like your machine.

→ Compare with [MassTransit retry/DLQ](../MassTransit/04-Reliability-Retry-DLQ-Outbox-Inbox.md).

---

## 🧠 Quick recall
- **Transient → immediate (5×) · Semi-transient → delayed · Systemic → error queue.**
- Error queue has the stack trace; **replay** after fixing.
- Failed handler = transaction rolled back, message stays.

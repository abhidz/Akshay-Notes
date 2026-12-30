# Retry: Ignore Permanent Errors (transient vs permanent)

Part of the hardening list, see [8_MassTransit-Hardening-Topics.md](8_MassTransit-Hardening-Topics.md) (Topic 3). Related: [5_Error-Queue-And-Retry.md](5_Error-Queue-And-Retry.md). Notes only, not implemented in code.

---

## 1. Problem

`NotificationService` retries every exception:

```csharp
cfg.UseMessageRetry(r => r.Exponential(retryLimit: 3, ...));
```

| Error type | Examples | Does a retry help? |
|---|---|---|
| Transient | timeout, deadlock, 503, connection dropped | Yes, may work next time |
| Permanent | validation failed, case not found, bad data, domain rule broken, "invalid column name" | No, same input fails the same way |

Today a permanent error goes through all retries before `_error`:

```text
Attempt 1: ValidationException -> wait 1s
Attempt 2: ValidationException -> wait 3s
Attempt 3: ValidationException -> wait 7s
Attempt 4: ValidationException -> _error
```

About 11 seconds wasted, the queue is held up, and the same failure repeats for nothing.

---

## 2. Goal

```text
ValidationException -> _error immediately (no retries)
TimeoutException    -> retry 3 times, then _error
```

---

## 3. Fix: `r.Ignore<T>()`

```csharp
cfg.UseMessageRetry(r =>
{
    r.Exponential(retryLimit: 3,
        minInterval: TimeSpan.FromSeconds(1),
        maxInterval: TimeSpan.FromSeconds(30),
        intervalDelta: TimeSpan.FromSeconds(2));

    // permanent errors: never retry, go straight to _error
    r.Ignore<ValidationException>();
    r.Ignore<ArgumentException>();
    r.Ignore<KeyNotFoundException>();
});
```

- `Ignore` means "do not retry this exception", the message is faulted and moved to `_error` right away.
- Ignored exceptions still end in `_error`, they are not swallowed. You can still replay them after a fix.

---

## 4. Two styles: block-list or allow-list

| Style | API | Meaning |
|---|---|---|
| Block-list | `r.Ignore<T>()` | Retry everything except these |
| Allow-list | `r.Handle<T>()` | Retry only these, everything else goes to `_error` |

```csharp
// allow-list: retry only known transient errors
r.Handle<TimeoutException>();
r.Handle<SqlException>(ex => ex.Number == 1205);   // 1205 = deadlock victim
```

Rule of thumb:
- Block-list is the simple default. Risk: an unknown permanent error is still retried (just wasteful).
- Allow-list is safer for noisy dependencies. Risk: an unlisted transient error skips retry and goes to `_error` too early.

---

## 5. Gotchas

- Do not retry what you cannot repeat safely. Retry re-runs the whole consumer, so the handler must be idempotent, see [43_Inbox-And-Idempotent-Consumers.md](43_Inbox-And-Idempotent-Consumers.md).
- Wrapped exceptions: if your code wraps a validation error in another exception type, `Ignore<ValidationException>` will not match the outer type. Throw the real type, or ignore the wrapper.
- Decide transient vs permanent by "will the same input succeed later?", not by the exception name.

---

## 6. Interview angle

"Retries are for transient faults. A validation or domain error will fail the same way every time, so retrying only wastes time and delays the queue. I configure retry with `Ignore` for permanent exceptions so they go straight to the `_error` queue, where they can be inspected and replayed after a fix. Transient ones like timeouts and deadlocks get exponential backoff, then `_error` if they still fail."

Quick check: is a deadlock-victim `SqlException` transient or permanent? ("Invalid column name"?)
Answer: deadlock is transient (retry often works). Invalid column name is permanent (code or schema bug).

---

## Status

- [x] Concept covered
- [ ] Optional: add `r.Ignore<...>()` to `NotificationService` retry config and throw a test `ValidationException` to see it skip retries

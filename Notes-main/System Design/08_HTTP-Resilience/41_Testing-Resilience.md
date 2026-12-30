# 41. HTTP Resilience: Testing Resilience (short)

## Problem

Resilience code runs **only when something is broken**, and that is rare and unplanned. If its first real run is during a real outage, you find the bug during the outage. Normal tests only walk the happy path, so they say nothing about it.

## What it is

**Fault injection**: make the dependency misbehave on purpose, then check what your service does.

```text
Payment returns 503, then 200   ->  order still succeeds?            (retry works)
Payment is slow (10 s)          ->  we give up after 2 s per attempt? (timeout works)
Payment fails 5 times in a row  ->  breaker opens, calls stop?        (breaker works)
8 orders at once, limit is 3    ->  5 rejected quickly?               (bulkhead works)
Recommendations return 503      ->  default list, status 200?         (fallback works)
Payment returns 400             ->  called only ONCE, no retry?       (we do not retry permanent errors)
```

The last one is the easiest to forget: also test what you must **not** do.

## Levels

| Level | How | In our POC |
| --- | --- | --- |
| Manual | A chaos switch on the fake service, plus request scenarios | **Done**: `POST /chaos?mode=...` and the scenarios in `Demo.OrderApi.http` |
| Automated test | xUnit test that starts the API in memory (`WebApplicationFactory`) and replaces the dependency with a fake that fails on command | Not built, `Demo.Tests` is empty on purpose |
| Fake HTTP server | A scripted fake server (WireMock.Net): "503 for the first 2 calls, then 200" | Not built |
| Chaos in the pipeline | Polly can inject faults and delays itself (the old Simmy library is part of Polly v8) | Not built |
| Chaos in real environments | Kill instances or add network faults in staging: Chaos Monkey, Toxiproxy, "game days" | Concept only |

## Why automate (even though manual was enough to learn)

Not for today, for the **future**. Next month someone sets `MaxRetryAttempts = 0`, removes the breaker, or starts retrying 400s. Nobody re-runs the manual scenarios, and you learn about it in the first outage. An automated test fails the build at once.

## Tips

- Time-based tests are slow (2 s timeouts, a 15 s breaker wait). In tests use **short values** (for example 100 ms timeout, 1 s break) through configuration.
- Assert **how many calls reached the dependency**, not only the final status. "Order succeeded" can hide 3 calls.
- Fake the dependency, but remember it is not the real service: keep a few checks in a real environment too.
- Chaos in production only after observability is in place (see note 40). You cannot learn from a failure you cannot see.

## Interview one-liner

> "Resilience code only runs when something fails, so I test it with fault injection: a fake dependency that returns 503, times out or is flaky, and I assert the retry, breaker, timeout, bulkhead and fallback behave as designed, including that permanent errors are not retried and how many calls reached the dependency. At larger scale I use chaos testing in staging."

## Quick check

Why check "how many calls reached Payment" and not only the order status? (A successful order can hide retries: 3 calls for one order is a 3x load on a sick service.)

Next: [42_Interview-Angle.md](42_Interview-Angle.md).

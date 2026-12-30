# 33. HTTP Resilience: Idempotency and Safe Retries

## Problem
Retry + lost response = duplicate.

```
Order API  --POST /payments (Rs 500)-->  Payment API
Payment charges the card, saves the row, sends 200 OK
          <-- response lost (network drops it) --
Order API sees timeout -> retries -> Payment charges AGAIN
Customer charged Rs 1000.
```

Order API cannot tell "request never arrived" from "request worked, response lost". Retrying blindly is dangerous for anything that changes data.

## What
An operation is **idempotent** if doing it once or many times gives the **same final result**.

- `SET balance = 500` is idempotent (run 5 times, still 500).
- `balance = balance + 100` is NOT idempotent (run 5 times, +500).

## HTTP methods

| Method | Idempotent by spec? | Safe to retry? |
| --- | --- | --- |
| GET, HEAD, OPTIONS | Yes | Yes |
| PUT (replace whole resource) | Yes | Yes |
| DELETE | Yes (2nd delete = still gone, may return 404) | Yes |
| **POST** (create, charge, send email) | **No** | **No, unless idempotency key** |
| PATCH | Depends | Usually no |

Note: the spec says PUT/DELETE *should* be idempotent. Your code must actually make them so.

## Solution: Idempotency Key (Stripe pattern)
Client generates a unique key (GUID) **once per business operation** and sends it on every attempt, including retries.

```
POST /payments
Idempotency-Key: 7b1f-...-91
{ "orderId": 42, "amount": 500 }
```

Server logic:
1. Look up the key in a store.
2. **Not found**: process the request, save `key -> response`, return it.
3. **Found (completed)**: do NOT process again, return the **saved response**.
4. **Found (still in progress)**: return 409 Conflict (or wait), never run twice in parallel.
5. **Found but body differs** (same key, different amount): return 422, it is a client bug.

Retry timeline:
```
attempt 1: key K -> charged, response saved, response lost
attempt 2: key K -> server finds K -> returns saved 200 (no second charge)
```

## C# server side (SQL Server + EF Core)

Table with a **unique constraint** on the key. The database enforces "only one", even with 2 parallel requests.

```csharp
public class IdempotencyRecord
{
    public string Key { get; set; } = default!;      // unique index
    public string RequestHash { get; set; } = default!;
    public int? StatusCode { get; set; }             // null = in progress
    public string? ResponseBody { get; set; }
    public DateTime CreatedUtc { get; set; }
}

// Endpoint
app.MapPost("/payments", async (HttpRequest req, PaymentRequest body, AppDbContext db) =>
{
    var key = req.Headers["Idempotency-Key"].ToString();
    if (string.IsNullOrEmpty(key)) return Results.BadRequest("Idempotency-Key required");

    var hash = Hash(body);
    var existing = await db.Idempotency.FindAsync(key);
    if (existing is not null)
    {
        if (existing.RequestHash != hash) return Results.UnprocessableEntity();
        if (existing.StatusCode is null) return Results.Conflict();      // in progress
        return Results.Content(existing.ResponseBody!, "application/json", null, existing.StatusCode);
    }

    db.Idempotency.Add(new IdempotencyRecord { Key = key, RequestHash = hash, CreatedUtc = DateTime.UtcNow });
    try { await db.SaveChangesAsync(); }                 // unique index: second parallel request fails here
    catch (DbUpdateException) { return Results.Conflict(); }

    var result = await ChargeCardAsync(body);            // real work

    var record = await db.Idempotency.FindAsync(key);
    record!.StatusCode = 200; record.ResponseBody = JsonSerializer.Serialize(result);
    await db.SaveChangesAsync();
    return Results.Ok(result);
});
```

Better: save the business change and the idempotency record in **one transaction**, so a crash cannot leave them out of sync.

## C# client side

```csharp
var key = Guid.NewGuid().ToString();     // once per business operation, NOT per attempt
var req = new HttpRequestMessage(HttpMethod.Post, "/payments") { Content = json };
req.Headers.Add("Idempotency-Key", key);
await _client.SendAsync(req, ct);        // resilience handler may retry; same key is reused
```

Important: build the key **outside** the retry loop. A new key per attempt defeats the whole point.

Polly note: by default `HttpRetryStrategyOptions` retries every HTTP method. For POST without a key, turn retry off for that call:

```csharp
ShouldHandle = args => ValueTask.FromResult(
    args.Outcome.Result?.RequestMessage?.Method != HttpMethod.Post ||
    args.Outcome.Result.RequestMessage.Headers.Contains("Idempotency-Key"))
```

## Other ways to get idempotency (no header)
- Natural unique key: `OrderId` with a unique index, second insert fails, return the existing row.
- Make the operation set-based: `UPDATE ... SET status='Paid' WHERE id=42 AND status='Pending'`.
- Messaging: same idea is the **idempotent consumer / inbox table** (Messaging hardening topic).

## Doubts cleared (FAQ)

**Is `Idempotency-Key` a hack?** No. It is a widely used convention and an IETF draft is standardizing it. The header name is just a label, the idea (unique ID per business operation) is what matters.

**What is the "Stripe pattern"?** Named after the Stripe company, which popularized it (about 2017). Just a nickname, the technique is generic.

**Crux:** send one unique ID per business operation on every attempt, so the server can check "have I already processed this?" on a retry.

**Header names differ per company** (same idea):
- Stripe, Adyen: `Idempotency-Key`
- PayPal: `PayPal-Request-Id`
- Razorpay: only on some APIs (e.g. `X-Payout-Idempotency` for payouts)
- AWS: `ClientToken` parameter on many create APIs (e.g. EC2 `RunInstances`: same token twice = one instance)

**`ClientToken` vs `ClientSecret`:** unrelated. `ClientToken` = idempotency key. `ClientSecret` = OAuth credential to authenticate the app. "Client" just means the caller.

**If my request already has a GUID, do I need a separate key?** Case by case. The existing GUID IS the idempotency key if all of these hold:

| Condition | Why |
| --- | --- |
| Generated by the **client**, before the first call | A server-generated ID does not exist on attempt 1 |
| **Same value on every retry** | New GUID per attempt = no protection |
| Server **enforces uniqueness** (unique index) | Otherwise it is only a label |
| Server **returns the stored result** on a repeat | Otherwise retry gets an error, not the original answer |

Works without a new header: `PUT /orders/{orderGuid}` (ID in URL, idempotent by design), or a command/message with `OrderId` / `CommandId` plus a unique index.

A separate `Idempotency-Key` header is still useful when: one generic middleware should protect many endpoints, you want a payload hash to catch "same key, different body", you want to store and replay the full response, or the operation has no natural ID (e.g. "charge this card").

## Save the key BEFORE or AFTER the work? (industry approach)

Simple idea: pass a unique key, and if the key already exists in the store, do not perform the operation again, return the saved answer. The only question is **when to save the key**.

| | Save AFTER success (simple) | Save BEFORE the work (production) |
| --- | --- | --- |
| Steps | 1. key exists? return saved answer. 2. else do the work. 3. success (2xx)? save key + answer. 4. failed? save nothing | 1. insert the key first as "in progress" (unique index). 2. do the work. 3. fill in the answer |
| Two requests with the same key at the same instant | Both find nothing and **both run the work** (the gap) | The unique index lets only one win, the other gets 409 |
| Work fails | Nothing saved, retry runs again | The key must not stay stuck |
| Used by | POCs, low-risk operations | Payment systems, Stripe-style APIs |

### Timelines with "save after success"

```text
flaky: attempt 1 -> key not found -> work fails (503) -> nothing saved
       attempt 2 -> key not found -> work succeeds    -> save key = answer       (1 payment)

drop:  attempt 1 -> key not found -> work succeeds (payment saved) -> save key = answer, but the connection is cut
       attempt 2 -> key FOUND     -> skip the work, return the saved answer      (1 payment, not 3)
```

### Why "save before" has a stuck-key problem
If the key is written as "in progress" before the work and the work then fails (flaky 503, nothing charged), the key stays "in progress" forever. The retry finds it, gets 409, and never charges. So a failed attempt must remove the key. (Saving the failure as the answer instead would replay the same 503 forever, so retry could never succeed.) Rule: **delete on failure, keep on success**.

### What the industry does (production level)

1. **Reserve the key first** in a row with a **unique constraint**. Only one request wins, which closes the same-instant gap. The loser gets 409 or waits.
2. **One database transaction** when the receipt and the business data are in the same database:

```text
BEGIN TRANSACTION
  insert idempotency key     (unique index)
  insert payment
  save the response
COMMIT
```

   If anything fails the transaction **rolls back** and the key disappears by itself. That is the "delete on failure" for free.
3. **Keep the key long enough** (24 h to 7 days), and add a unique business key (like `OrderId`) as a permanent backstop.
4. **Work that calls an outside system** (a real card network) cannot be rolled back. Big systems store progress steps on the key row (recovery points, see Brandur Leach's "Implementing Stripe-like Idempotency Keys in Postgres"), and a retry continues from the last finished step.
5. Stripe's docs say they save the result of the **first** request for a key, even a failure, and replay it. A client that gets a definitive failure uses a **new** key. A network error or timeout means the client retries with the **same** key. Details differ between companies, "reserve first with a unique constraint" is the common core.

### In the POC (`ResiliencePoc`)
Not coded, on purpose: it is a lot of code for one idea. What the POC showed: `drop` mode + retry = **3 payments for 1 order** (the problem). How it would be fixed in Order API and Payment API:
- Order API sends `Idempotency-Key: <orderId>`. The `orderId` is a GUID created once, before the first attempt, so every retry carries the same value.
- Payment API: one middleware (generic) + a shared idempotency table, as in the section below. Replay only for 2xx answers. Same key with a different body gives 422.
- Only the first same-instant race needs the "reserve first" version. Our retries come one after another (200 ms or more apart), so "save after success" would be enough for the demo.

## Generic middleware: where is the key checked?

Why a header helps: with your own GUID inside the body, each endpoint has a different field (`paymentId`, `orderGuid`, `refundRef`), so each needs its own duplicate-check code (50 endpoints = 50 times). With one standard `Idempotency-Key` header, **one middleware** protects all POST endpoints and never looks at the body.

The middleware does NOT look in the Payments / Orders / Refunds tables. It uses **one separate shared idempotency table** (a "receipt book"):

| Key (unique index) | Method + Path | RequestHash | Status | ResponseBody | Created |
| --- | --- | --- | --- | --- | --- |
| 7b1f-91 | POST /payments | a3f... | 200 | {"paymentId":1} | 10:00:01 |
| c9d2-44 | POST /orders | 5e1... | 201 | {"orderId":42} | 10:00:05 |
| e8a0-17 | POST /refunds | 9b7... | 200 | {"refundId":7} | 10:01:10 |

Each API still saves its own data in its own table. This table only stores "key -> what I answered".

`store.GetAsync(key)` = `SELECT ... WHERE Key = @key` on that one table (fast, unique index).

```text
First request (POST /orders, key c9d2-44)
1. GetAsync(key) -> not found
2. INSERT row (key, hash, Status = null = in progress). Unique index: of 2 parallel requests only one wins
3. Call real endpoint -> saves into Orders table as usual
4. Middleware captures response -> UPDATE row: Status=201, ResponseBody=...
5. Return response

Retry (same key)
1. GetAsync(key) -> found, Status=201
2. Return saved ResponseBody. Orders endpoint NOT called, no duplicate.
```

Watch out:
- **Key scope:** same key sent to /orders and /payments by mistake would collide. Store key + path (or + user id) as the composite key.
- **Atomicity:** if the idempotency table is in the same DB as the business tables, save both in ONE transaction. Otherwise a crash between step 3 and 4 leaves order saved but no receipt, and a retry duplicates. With Redis this gap exists, so money flows prefer the same DB.

Choose: few endpoints with natural IDs = use the GUID you already have. Many POST endpoints or a public API = one middleware + header.

## Is the shared idempotency table standard practice? Retention and cleanup

Yes, standard, not just our idea.
- **Stripe:** stores key + saved response, expires keys after about 24 h. Design described in Brandur Leach's article "Implementing Stripe-like Idempotency Keys in Postgres".
- **PayPal, Adyen, AWS:** same idea, different header/param names and retention (check each doc).
- **AWS Lambda Powertools** (also for .NET) idempotency utility: key + response in DynamoDB with TTL.
- **IETF draft** for the `Idempotency-Key` header.
- **Messaging:** same concept = inbox table (Messaging hardening topic).

Retention is a business decision: TTL must be **longer than the longest realistic retry window**.
- 24 h: common for sync APIs (clients retry within seconds or minutes).
- 7 days or more: late retries, queues, payment reconciliation.
- Longer is rarely needed (big table, cost).
A retry after the TTL is treated as a new request (that is the trade-off).

### What happens when a retry arrives after the TTL (example, TTL = 24 h)

```text
Day 1, 10:00  POST /payments key K -> charged Rs 500, receipt saved, response lost
Day 2, 10:01  cleanup job deletes the receipt (older than 24 h)
Day 3, 09:00  client finally retries with key K
              -> receipt NOT found -> treated as a new request -> charged AGAIN (duplicate)
```

So a short TTL with no safety net is NOT acceptable for money. Three layers:

1. **Client retry limit < server TTL, with a buffer.** Example: client stops retrying after 1 h, server TTL 7 days. This pairing is the real contract.
2. **Keeping data longer is cheap.** 1 M requests/day, about 1 KB per row: 24 h = 1 GB, 7 days = 7 GB, 30 days = 30 GB. Partition by date and drop old partitions, or archive. Critical flows often use 7 to 30 days. Stripe's 24 h is not a universal rule.
3. **Permanent backstop in business data:** a unique constraint on a business ID, never deleted:
   `CREATE UNIQUE INDEX UX_Payments_OrderId ON Payments(OrderId);`
   A very late retry after the receipt is gone is rejected by the database.

| Layer | Role |
| --- | --- |
| Idempotency receipt table | Fast replay of saved response for normal retries |
| Client max retry window | Keeps retries inside the TTL |
| Unique business key in the real table | Permanent backstop for rare late retries |

Low-risk operations (send notification): 24 h TTL is fine. Money: longer TTL plus the unique constraint.

Cleanup:

| Store | Cleanup |
| --- | --- |
| SQL Server table | Background job (`BackgroundService` / SQL Agent): `DELETE WHERE CreatedUtc < now - 24h` in batches. Index on `CreatedUtc` |
| Redis | `EXPIRE` / TTL, automatic |
| DynamoDB | TTL attribute, automatic |

## Industry
- **Stripe, Adyen:** `Idempotency-Key` header, keys kept about 24 h. PayPal: `PayPal-Request-Id`. AWS: `ClientToken`.
- Standard IETF draft: `Idempotency-Key` header.

## Trade-offs
| Choice | Benefit | Cost |
| --- | --- | --- |
| Idempotency key store | Safe retries, no double charge | Extra table/Redis, extra read + write per request |
| Short key TTL (24 h) | Table stays small | Retry after TTL = treated as new request |
| Store in same DB transaction | Strong consistency | Couples to the primary DB |
| Redis for keys | Fast | Can lose keys, needs care for money flows |
| No key, but retry | Simple | Duplicates |
| No key, no retry on POST | No duplicates | User sees failures for transient glitches |

## Interview one-liner
> "Retries are only safe for idempotent operations. GET, PUT, DELETE already are. For POST I use an Idempotency-Key: client generates it once per operation, server stores key and response under a unique constraint, and returns the saved response on a repeat. Same key with a different body is rejected."

## Quick check
Why must the key be created outside the retry loop? (A new key per attempt makes the server treat every retry as a new request, so duplicates come back.)

Next: **#6 Circuit breaker**.

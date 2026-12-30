# 🔄 Async / Await in a REST API

> **Q: What is the use of `async/await` in a REST API?**
> **A:** It **frees the thread while waiting on I/O** so the server can handle more requests → better **scalability**.

## ❌ Without async (blocking)
Thread waits (DB query, external API call) doing nothing → threads run out → **thread starvation** → fewer concurrent requests.

## ✅ With async
```csharp
public async Task<IActionResult> GetOrders()
{
    var orders = await _db.Orders.ToListAsync();   // thread released here
    return Ok(orders);                              // any free thread resumes
}
```

```
Request 1 ──▶ Thread A ──await DB──▶ (A returns to pool, serves Request 2)
                                      DB done ──▶ any free thread resumes Request 1
```

## Benefits
- More threads available for **new** requests → better efficiency & concurrency
- Better responsiveness
- Improved API **scalability**

## ⚠️ Clarification — backend vs frontend
Async on the **server** is about **thread usage**.
The **frontend never waits** for the response anyway (browser JS is non-blocking) — it continues running other code while waiting. So async/await in the backend does **not** change what the client experiences for one request; it increases how many requests the server can serve at once.

## Rules
- Async **all the way** — don't mix with `.Result` / `.Wait()` (deadlock risk).
- Pass `CancellationToken` ([notes](14-CancellationToken.md)).
- Use it for **I/O-bound** work (DB, HTTP, files), not CPU-bound.

# Concurrency: CancellationToken and Channel of T

Concept note (theory + interview prep). Follows [19_Concurrency-Starvation-And-Synchronization.md](19_Concurrency-Starvation-And-Synchronization.md).

---

## 1. `CancellationToken`

**Problem:** the user closes the tab (or Angular cancels the HTTP call) but the server keeps working on a 10-second report, query, and API call. That wastes threads, DB time, and money.

It is **cooperative** cancellation: nothing is killed, the code checks the token and stops itself.

- `CancellationTokenSource` = the one who can **cancel**.
- `CancellationToken` = what you **pass around** to be watched.

ASP.NET Core supplies one automatically (it fires when the client disconnects). Add it as a parameter and **forward it to every async call**:

```csharp
[HttpGet("report")]
public async Task<IActionResult> GetReport(CancellationToken ct)
{
    var data = await _service.BuildReportAsync(ct);
    return Ok(data);
}

public async Task<Report> BuildReportAsync(CancellationToken ct)
{
    var orders = await _db.Orders.Where(o => o.Date > cutoff).ToListAsync(ct);  // EF cancels the SQL query
    var rate   = await _http.GetFromJsonAsync<Rate>(url, ct);                    // HTTP call is cancelled
    return new Report(orders, rate);
}
```

If you accept a token but call `ToListAsync()` without passing it, the query keeps running on the DB after the client is gone. Cancellation stops at the point where you stop forwarding it.

### Do we write `if (ct.IsCancellationRequested) return;` between calls? No.

```csharp
var a = await CallAAsync(ct);
var b = await CallBAsync(ct);
// ...
var j = await Call10Async(ct);
```
If the client disconnects during call C: C itself stops (the real network or SQL call is cancelled), it throws `OperationCanceledException`, and that **skips everything after it**. No manual `if` needed.

Why the manual `if` is worse:
1. It cannot cancel a call already in progress (an 8-second call is only noticed after it finishes).
2. A silent `return` makes the caller think the work succeeded with a half result. An exception states the truth.

### How do `ToListAsync` / `HttpClient` know it was cancelled?
They do not poll with `if`. They **register a callback** on the token:

```csharp
// Simplified idea of what happens inside EF Core / SqlClient
using (ct.Register(() => sqlCommand.Cancel()))   // "if cancelled, run this"
{
    return await sqlCommand.ExecuteReaderAsync();
}
```
Flow:
1. Client disconnects, ASP.NET Core calls `cts.Cancel()`.
2. The token runs all registered callbacks immediately.
3. The callback does the real work: SQL gets `SqlCommand.Cancel()` (an "attention" signal to SQL Server), HttpClient aborts the connection.
4. The waiting `await` completes with `OperationCanceledException`.

The token is a **flag plus a list of callbacks**. This lets it cancel a call that is in the middle of waiting, which a manual `if` cannot do. Libraries only use `ThrowIfCancellationRequested()` inside their own loops (e.g., between rows).

### Your responsibility

| Layer | Job |
|---|---|
| You | Accept `ct`, forward it to every async call |
| EF / HttpClient / SqlClient | Register callbacks and stop real work |
| Your own CPU loop | `ct.ThrowIfCancellationRequested()` (throw, not silent return) |
| Critical work that must finish | Don't pass the request token (use `CancellationToken.None`) |

```csharp
foreach (var item in items)
{
    ct.ThrowIfCancellationRequested();
    Process(item);
}
```

### Timeouts

```csharp
using var cts = new CancellationTokenSource(TimeSpan.FromSeconds(5));
await _paymentApi.ChargeAsync(order, cts.Token);

// Combine with the request token: whichever comes first
using var linked = CancellationTokenSource.CreateLinkedTokenSource(ct);
linked.CancelAfter(TimeSpan.FromSeconds(5));
await _paymentApi.ChargeAsync(order, linked.Token);
```

### On cancel
The awaited call throws `OperationCanceledException`. ASP.NET Core treats it as normal (no 500). If you catch it, don't log it as an error:

```csharp
try { await DoWorkAsync(ct); }
catch (OperationCanceledException) { /* expected */ }
```

Caution: don't cancel the middle of work that must complete as a unit (for example after the payment is charged but before the order is saved). Make it atomic (transaction) or use `CancellationToken.None`.

## 2. `Channel<T>`

**Problem:** checkout does save order, send email, generate invoice PDF, update analytics. If the request does all of them, the user waits 5 seconds, and a slow email server slows or fails checkout. We want: save the order, **return immediately**, do the rest in the background.

`Channel<T>` is an **in-memory async queue** (thread-safe, waiting does not block a thread):

```
Request ──write──▶ [ item ][ item ][ item ] ──read──▶ BackgroundService
 (producer)               Channel<T>                    (consumer)
```

```csharp
// Registered as a singleton
public class EmailQueue
{
    private readonly Channel<EmailJob> _channel =
        Channel.CreateBounded<EmailJob>(new BoundedChannelOptions(1000)
        {
            FullMode = BoundedChannelFullMode.Wait   // backpressure
        });

    public ValueTask EnqueueAsync(EmailJob job, CancellationToken ct) =>
        _channel.Writer.WriteAsync(job, ct);

    public IAsyncEnumerable<EmailJob> ReadAllAsync(CancellationToken ct) =>
        _channel.Reader.ReadAllAsync(ct);
}
```

Producer (controller):

```csharp
await _db.SaveChangesAsync(ct);
await _queue.EnqueueAsync(new EmailJob(order.Id), ct);   // microseconds
return Ok(order.Id);                                     // user is not waiting for the email
```

Consumer (background worker):

```csharp
public class EmailWorker : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        await foreach (var job in _queue.ReadAllAsync(stoppingToken))
        {
            try { await _emailService.SendAsync(job); }
            catch (Exception ex) { _logger.LogError(ex, "Email failed"); }  // one failure must not kill the worker
        }
    }
}
```

### Bounded vs unbounded

| | Behavior |
|---|---|
| Unbounded | Never blocks the producer, but if the consumer is slower, the queue grows until you **run out of memory** |
| Bounded(1000) | When full, the producer waits (or drops, per `FullMode`). That is **backpressure** and protects memory |

Prefer bounded in production.

### Trade-offs

| Limit | Consequence |
|---|---|
| In memory only | App restart or crash **loses queued items** |
| One process | Not shared across servers |
| No retry / dead-letter built in | You build it |

- Non-critical and OK to lose (analytics, cache warming, logging): `Channel<T>` is fine.
- Critical (order confirmations, payments, inventory events): use a **durable queue** (RabbitMQ / Azure Service Bus) or the **outbox pattern**.

---

## Interview one-liners

- "`CancellationToken` is cooperative cancellation. ASP.NET Core supplies one that fires on client disconnect; I pass it through every async call so abandoned requests stop consuming resources, add timeouts with `CancelAfter`, and avoid cancelling critical atomic work."
- "Libraries don't poll the token; they register a callback that cancels the real operation (SqlCommand.Cancel, abort the connection)."
- "I never write `if (ct.IsCancellationRequested) return;`. I forward the token; for CPU loops I use `ThrowIfCancellationRequested()`."
- "`Channel<T>` is an async, thread-safe in-memory producer/consumer queue. Bounded capacity gives backpressure, a `BackgroundService` consumes, and because it is in memory, critical work goes to a durable queue or outbox."

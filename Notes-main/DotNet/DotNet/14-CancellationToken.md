# 🛑 CancellationToken

> **One line:** A token used to **gracefully cancel** long-running / async operations — e.g. client disconnects, user navigates away, timeout.

| Class | Role |
|-------|------|
| **`CancellationTokenSource`** | The **controller** — creates tokens and calls `.Cancel()` |
| **`CancellationToken`** | The **signal** passed to methods; check `IsCancellationRequested` |

---

## 1️⃣ In a controller — the easy way ⭐

ASP.NET Core **automatically** binds a token that fires when the client aborts (user navigates away / closes tab). Just add a parameter and **pass it down**:

```csharp
[HttpGet]
public async Task<ActionResult<IEnumerable<YourModel>>> GetData(CancellationToken cancellationToken)
{
    var data = await _repo.GetDataAsync(cancellationToken);   // pass to repo / EF / HttpClient
    return Ok(data);
}
```

Within code:
```csharp
while (!cancellationToken.IsCancellationRequested)
{
    await Task.Delay(1000, cancellationToken);
}
```

Catch when cancelled:
```csharp
try { ... }
catch (OperationCanceledException)   // TaskCanceledException derives from this
{
    return BadRequest("Operation canceled.");
}
```

## 2️⃣ Inject via DI (outside controllers)

```csharp
public class MyService
{
    private readonly CancellationToken _cancellationToken;
    public MyService(IHttpContextAccessor accessor)
        => _cancellationToken = accessor.HttpContext.RequestAborted;   // fires when request aborted
}
```

---

## 3️⃣ Timeout — `CancellationTokenSource`

```csharp
using var cts = new CancellationTokenSource(TimeSpan.FromSeconds(30));   // auto-cancel after 30s
try
{
    var result = await _service.PerformLongRunningOperation(cts.Token);
    return Ok(result);
}
catch (OperationCanceledException)
{
    return StatusCode(408, "Request timed out.");
}
```

## 4️⃣ ⭐ Two reasons to cancel → **Linked token**

Scenario: calling several external APIs one-by-one. Cancel if:
1. **One API call fails** → we cancel manually (`cts.Cancel()`)
2. **User navigates away** → request's `cancellationToken`

Combine them:
```csharp
using var cts = new CancellationTokenSource();

using var linked = CancellationTokenSource.CreateLinkedTokenSource(cts.Token, cancellationToken);

foreach (var url in bookCoverUrls)
{
    var response = await httpClient.GetAsync(url, linked.Token);

    if (!response.IsSuccessStatusCode)
    {
        cts.Cancel();          // 1. api call failed → cancel the rest
        return null;
    }
    // 2. user navigates away → `cancellationToken` cancels `linked` automatically
}
```
- Pass only `cancellationToken` if you only care about user-navigates-away.
- When cancelled you'll see `TaskCanceledException: A task was canceled` in logs.

---

## 5️⃣ Frontend equivalent — `AbortController` (JS)

```js
let controller = new AbortController();
const response = await fetch('/data/fetch-data', { method: 'GET', signal: controller.signal });
// cancel:
controller.abort();     // → server's CancellationToken fires

// catch:
if (error.name === 'AbortError') { /* "Request was canceled." */ }
```

---

## 🧠 Quick recall
- Add `CancellationToken` param to async actions and **propagate it**.
- `RequestAborted` = token for client disconnect.
- Multiple cancel reasons → `CreateLinkedTokenSource`.
- Benefit: stops wasted DB/API work, saves resources.

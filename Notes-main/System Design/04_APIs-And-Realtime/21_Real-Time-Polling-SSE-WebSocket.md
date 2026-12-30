# Real-Time: Polling, Long Polling, SSE, WebSocket

Concept note (theory + interview prep). Follows [20_Concurrency-CancellationToken-And-Channel.md](../06_DotNet-Concurrency/20_Concurrency-CancellationToken-And-Channel.md).
Next: [22_WebSocket-Scaling-Backplane-And-Reliability.md](22_WebSocket-Scaling-Backplane-And-Reliability.md).

---

## 1. Problem

Another agent updates a case. How does your browser find out? Plain HTTP is like letters: the client asks, the server answers, and the **server can never start talking first**.

## 2. Four ways to get updates

| | Polling | Long polling | SSE | WebSocket |
|---|---|---|---|---|
| Idea | Ask every N seconds | Ask, server **holds** the answer until a change | One open response, server keeps writing | One open connection, both sides talk |
| Direction | Client asks | Client asks | Server to client only | Both ways |
| Freshness | Delayed up to N s | Near instant | Instant | Instant |
| Cost | Many wasted requests | A new request per update | One connection | One connection, tiny frames |
| Reconnect | n/a | Client calls again | Browser auto-reconnects | You write it (SignalR does) |

Polling is just "call again after a fixed period". It is the simplest and still used.

Polling cost example: 10,000 users x 1 request per 5 s = **2,000 req/s**, most answers are "no change". Poll faster for freshness and load goes up; poll slower and data is stale.

### Long polling

```csharp
[HttpGet("cases/{id}/wait")]
public async Task<IActionResult> Wait(int id, CancellationToken ct)
{
    var changed = await _notifier.WaitForChangeAsync(id, TimeSpan.FromSeconds(30), ct);
    return changed ? Ok(await _db.Cases.FindAsync(id)) : NoContent();
}
// Client gets the response, then immediately calls again
```

### SSE: how the connection stays open

A normal response ends. For SSE the server **never finishes the response**: it sends `Content-Type: text/event-stream` with no `Content-Length`, and keeps writing chunks. In ASP.NET Core the action simply does not return (it sits in a loop).

How a change reaches the open connection: a shared in-memory hub (here one `Channel<T>` per connection).

```csharp
public class CaseNotifier   // singleton
{
    private readonly ConcurrentDictionary<Guid, Channel<string>> _clients = new();

    public (Guid id, ChannelReader<string> reader) Subscribe()
    {
        var ch = Channel.CreateUnbounded<string>();
        var id = Guid.NewGuid();
        _clients[id] = ch;
        return (id, ch.Reader);
    }
    public void Unsubscribe(Guid id) => _clients.TryRemove(id, out _);
    public void Publish(string msg) { foreach (var ch in _clients.Values) ch.Writer.TryWrite(msg); }
}

[HttpGet("cases/stream")]
public async Task Stream(CancellationToken ct)
{
    Response.ContentType = "text/event-stream";
    var (id, reader) = _notifier.Subscribe();
    try
    {
        await foreach (var msg in reader.ReadAllAsync(ct))   // sleeps, no CPU
        {
            await Response.WriteAsync($"data: {msg}\n\n", ct);
            await Response.Body.FlushAsync(ct);
        }
    }
    finally { _notifier.Unsubscribe(id); }
}
// Browser: new EventSource("/cases/stream")
```

Flow: case saved, `Publish`, channel written, loop wakes, response written, `EventSource.onmessage` fires.

**Catch:** this hub lives in one server's memory. With 2 servers behind a load balancer it breaks (see note 22).

### SSE: who opens the connection, and what happens after a reload or restart?

SSE is a normal GET request that the server keeps open, so the **client always opens it**, never the server. When the connection ends, nothing streams until the client asks again.

| What happened | What occurs |
|---|---|
| Page reloaded, app closed and reopened | Old connection is gone. The page-load code runs again and opens a new `EventSource` (Angular: open in `ngOnInit`, close in `ngOnDestroy`) |
| Server restarted or network dropped | The browser's `EventSource` **reconnects by itself** (after about 3 s), no code needed |
| Tab closed | No connection, nothing is sent until the page is opened again |

**Missed events:** SSE does not store events for you. While the connection was closed, changes may have happened. So the usual pattern is two steps:

```text
1. Page load:  GET /cases              -> current state (snapshot)
2. Then open:  new EventSource("/cases/stream") -> only the changes from now on
```

So "we already stream" does not remove the first normal API call.

For reconnects inside a session, SSE has a built-in helper: the server tags each event with `id: 105`, the browser remembers the last id and sends it back in the `Last-Event-ID` header when it reconnects, and the server can resend what was missed since then. This only works if the server keeps recent events (for example in Redis).

One line: **SSE = a long GET. The page opens it on load, the browser reconnects it on drops, and a snapshot call fills the gap.**

## 3. WebSocket

HTTP is letters, WebSocket is a **phone call**: once connected, both sides talk any time, with no headers per message.

```
Alice <== open ==> Server <== open ==> Bob
Alice types "hi" -> Server receives -> Server pushes "hi" to Bob instantly
```

### Handshake (starts as normal HTTP, then upgrades)

```
Client: GET /chat  Upgrade: websocket  Connection: Upgrade  Sec-WebSocket-Key: ...
Server: HTTP/1.1 101 Switching Protocols  Upgrade: websocket  Sec-WebSocket-Accept: ...
```

- `101` means HTTP is finished; the same TCP connection now speaks the WebSocket protocol.
- Starting as HTTP lets it pass firewalls and proxies on 80/443 and reuse your auth (cookie or token on the handshake).

```javascript
const ws = new WebSocket("wss://myapp.com/chat");   // wss = over TLS
ws.onopen    = () => ws.send("hi");
ws.onmessage = (e) => console.log(e.data);
```

```csharp
app.UseWebSockets();
app.Map("/chat", async ctx =>
{
    using var ws = await ctx.WebSockets.AcceptWebSocketAsync();   // does the 101
    var buf = new byte[1024];
    var res = await ws.ReceiveAsync(buf, ctx.RequestAborted);
    await ws.SendAsync(buf.AsMemory(0, res.Count), WebSocketMessageType.Text, true, ctx.RequestAborted);
});
```

## 4. Which to use

- **SSE**: server talks, client listens. Notifications, live dashboards, streaming responses (ChatGPT-style).
- **WebSocket**: both talk often. Chat, games, collaborative editing.
- **Long polling**: fallback when nothing else works.
- **Polling**: fine when updates are rare or freshness is not critical.

## 5. In real life: SignalR

Nobody hand-writes the hub in a .NET shop. **SignalR** does connection tracking, groups, reconnect, and falls back WebSocket, SSE, long polling.

```csharp
public class CaseHub : Hub { }
await _hubContext.Clients.Group($"case-{id}").SendAsync("CaseUpdated", dto);
```

The raw version is worth knowing because interviews ask "how does the server push?" and "what breaks with 2 servers?".

## 6. Trade-off

Polling is stateless and easy to scale. Push needs open connections (memory, sockets, restarts), and that is where the real difficulty is.

## 7. Interview One-Liners

- Polling = ask on a timer; long polling = server holds the request until there is news.
- SSE = one open HTTP response, server to client only, auto-reconnect.
- WebSocket = HTTP upgrade (101), then a full-duplex connection with tiny frames.
- SSE for notifications, WebSocket when the client also sends often.
- In .NET use SignalR; the raw hub is only for understanding.

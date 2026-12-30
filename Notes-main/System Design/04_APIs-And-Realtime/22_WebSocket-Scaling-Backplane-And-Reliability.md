# WebSocket: Scaling, Backplane, Heartbeats, Reconnect, Fan-out

Concept note (theory + interview prep). Follows [21_Real-Time-Polling-SSE-WebSocket.md](21_Real-Time-Polling-SSE-WebSocket.md).

---

## 1. Problem: connections are stateful

HTTP forgets the client after each response. A WebSocket does not.

- 100,000 users online = 100,000 open sockets in server memory (OS file-descriptor limits apply).
- Server restart = **every connection drops**, all clients reconnect at once.
- A socket lives on **one server** for its whole life, so load balancing happens only at connect time. Old servers pile up connections; a newly added server gets none until clients reconnect.
- The load balancer must support the `Upgrade` header and have a long idle timeout (default is often 60 s, which kills quiet sockets). Sticky sessions may be needed for long-polling fallback.

## 2. Problem: two servers, user on the wrong one

```
Alice -- Server A        Bob -- Server B
Alice sends "hi" to Bob. Server A only knows its own sockets. Message lost.
```

### Fix: backplane (Redis pub/sub)

```
Alice -- Server A --\
                     >-- Redis pub/sub --<
Bob   -- Server B --/

1. Alice's message arrives at A  2. A publishes to Redis  3. all servers receive it
4. Server B finds Bob among its own sockets and pushes it
```

```csharp
builder.Services.AddSignalR().AddStackExchangeRedis("localhost:6379");
```

Don't track which server has the user: broadcast to all, the right one delivers. At very large scale use a managed service (Azure SignalR, AWS API Gateway WebSocket).

### Redis pub/sub memory

Pub/sub **does not store messages**, so there is nothing for `maxmemory` or eviction to act on. If nobody is subscribed, the message is dropped.

The only limit: the **per-subscriber output buffer**. A slow subscriber's buffer grows; default `client-output-buffer-limit pubsub 32mb 8mb 60` disconnects it (hard 32 MB, or above 8 MB for 60 s). It then misses messages and SignalR reconnects it.

| | Redis cache | Pub/sub | Streams |
|---|---|---|---|
| Stores data | Yes | **No** | Yes |
| Memory limit | `maxmemory`, eviction | Only the subscriber buffer | Yes (trim with `MAXLEN`) |
| Missed message | n/a | **Lost** | Can be replayed |

Need delivery guarantees or replay? Use Redis Streams or Kafka.

## 3. Dead connections: heartbeat and presence

A closed laptop or dropped Wi-Fi sends no goodbye. The server thinks the socket is alive.

**Heartbeat (ping/pong):** server pings every 15 to 30 s; no pong within the timeout = close and mark offline. It also stops load balancers killing the socket as idle.

```csharp
builder.Services.AddSignalR(o =>
{
    o.KeepAliveInterval = TimeSpan.FromSeconds(15);
    o.ClientTimeoutInterval = TimeSpan.FromSeconds(30);
});
```

**Presence** (online/offline) = heartbeat seen recently, usually a Redis key with a TTL.

## 4. Reconnect storms: backoff with jitter

Server restarts, 100,000 clients reconnect at the same instant and knock it over again.

```
retry after 1s, 2s, 4s, 8s ... capped at 30s, plus a random 0 to 1s (jitter)
```

```csharp
var conn = new HubConnectionBuilder()
    .WithUrl("https://myapp.com/hub")
    .WithAutomaticReconnect(new[] { TimeSpan.Zero, TimeSpan.FromSeconds(2),
                                    TimeSpan.FromSeconds(10), TimeSpan.FromSeconds(30) })
    .Build();
```

Same reason as Polly retry with jitter.

## 5. Missed messages while disconnected

Pub/sub is fire and forget, so messages sent while Bob was offline are gone.

**The DB is the source of truth; the socket is only a hint.**

1. Every message/change gets an increasing id (or version).
2. The client remembers the last id it saw.
3. On reconnect it calls REST: `GET /messages?after=1042`.
4. Then it resumes live push.

```csharp
conn.Reconnected += async _ =>
{
    var missed = await api.GetCasesChangedAfter(lastSeenVersion);
    ApplyUpdates(missed);
};
```

Cost: needs a durable store and ordered ids (links to Unique ID Generation). Benefit: no lost data. Real-time is best-effort, never the only path.

## 6. Fan-out

Fan-out = one message to many receivers. Same idea as RabbitMQ.

| | RabbitMQ | SignalR |
|---|---|---|
| Sender | Producer | Server code |
| Routing point | Exchange (fanout, direct, topic) | Hub (all, group, user) |
| Receivers | Queues, then consumers | Open sockets |
| Durable | Yes (queue stores) | No (disconnected client misses it) |

`Clients.All` = fanout exchange. `Clients.Group("case-42")` = topic/direct.

```csharp
await _hub.Clients.All.SendAsync("Announcement", "Maintenance at 10pm");
await _hub.Clients.Group("case-42").SendAsync("CaseUpdated", dto);
await _hub.Clients.User(userId).SendAsync("Notification", dto);

public class CaseHub : Hub
{
    public Task Watch(int caseId) => Groups.AddToGroupAsync(Context.ConnectionId, $"case-{caseId}");
}
```

**Scale problem:** a live match with 1M viewers turns one event into 1M socket writes.

Fixes:
- Send to **groups**, so the backplane carries one message per server, not per user.
- **Batch or throttle**: send the latest state every 500 ms, not every change.
- Send a small "case 42 changed" and let the client refetch details.
- Shard big rooms across servers.

Trade-off: push everything (fresh, expensive) vs small notification then pull (a bit slower, much cheaper).

## 7. Auth on WebSockets

The browser `WebSocket` API **cannot set an `Authorization` header** on the handshake. Options:

| Option | Notes |
|---|---|
| Cookie | Sent automatically on the handshake. Fine when the UI and API share a site (our BFF setup). Needs CSRF/Origin check. |
| Token in query string | `wss://app/hub?access_token=...`. Works, but URLs get logged by proxies and servers, so use a **short-lived** token. |
| Auth message after connect | Connect, then send the token as the first message; server closes the socket if invalid. Socket is open but unauthenticated for a moment. |

```csharp
// SignalR: read the token from the query string for the hub path only
options.Events = new JwtBearerEvents
{
    OnMessageReceived = ctx =>
    {
        var token = ctx.Request.Query["access_token"];
        if (!string.IsNullOrEmpty(token) && ctx.HttpContext.Request.Path.StartsWithSegments("/hub"))
            ctx.Token = token;
        return Task.CompletedTask;
    }
};
```

Also:
- Auth is checked **once at connect**. A token that expires later does not close the socket, so re-check or force a reconnect.
- Check authorization on **join** too (`Watch(caseId)`): can this user see case 42? Also validate the `Origin` header.

## 8. Backpressure

What if the server pushes faster than a client can read (slow phone, bad network)?

- Unread messages pile up in the server's per-connection send buffer, so memory grows per slow client. Thousands of slow clients can take the server down.
- Same idea as the Redis subscriber output buffer limit.

Fixes:
- **Bounded buffer** per connection, with a drop policy: drop oldest, or **keep only the latest state** (good for live updates, where old values are useless).
- **Conflate/throttle:** send the latest state every 500 ms instead of every change.
- **Disconnect** clients that stay too slow; they reconnect and recover from the DB (section 5).
- Keep payloads small (notify-then-pull).

```csharp
// In-process equivalent: bounded Channel that drops the oldest item
var ch = Channel.CreateBounded<string>(new BoundedChannelOptions(100)
{
    FullMode = BoundedChannelFullMode.DropOldest
});
```

Trade-off: dropping loses intermediate updates, so it only fits state-style data. For chat messages (every one matters) disconnect and resync instead of dropping.

## 9. Interview Answer

"Plain polling wastes requests, so for live case updates I'd use SSE or SignalR. WebSockets are stateful, so with multiple servers I add a Redis backplane so any server can deliver to any user. I add heartbeats to detect dead connections, reconnect with exponential backoff and jitter, and recover missed messages by asking the DB for changes after the last seen id. Pub/sub is fire and forget, so the DB is the source of truth."

## 10. Interview One-Liners

- Browsers can't set headers on a WebSocket handshake: use a cookie, a short-lived query-string token, or an auth message. Auth is checked at connect, so handle expiry and authorize group joins.
- Backpressure: bound the per-connection buffer, drop or conflate for state data, disconnect and resync for must-deliver data.

- Sockets are stateful: memory, restarts, uneven load, LB needs Upgrade support and long idle timeout.
- Backplane (Redis pub/sub) lets any server deliver to a user connected to another.
- Pub/sub stores nothing; only the slow-subscriber output buffer is limited. Streams or Kafka for replay.
- Heartbeat finds dead sockets; presence = recent heartbeat with TTL.
- Reconnect with exponential backoff plus jitter to avoid a storm.
- Recover with "give me changes after id X" from the DB.
- Fan-out cost grows with receivers; use groups, batching, and notify-then-pull.

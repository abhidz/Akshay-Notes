# 17. Real-Time: Polling, SSE, WebSockets: Answers

Questions: [01_Interview-Questions-By-Topic.md](../01_Interview-Questions-By-Topic.md) (Section 17)
Notes: [21_Real-Time-Polling-SSE-WebSocket](../../04_APIs-And-Realtime/21_Real-Time-Polling-SSE-WebSocket.md), [22_WebSocket-Scaling-Backplane-And-Reliability](../../04_APIs-And-Realtime/22_WebSocket-Scaling-Backplane-And-Reliability.md)

**Format for every question**
- **Say it:** the spoken answer, 30 to 60 seconds, first person. Cover it and recite from memory.
- **Why it's true:** the depth behind it, in case they dig.
- **Trap:** the follow-up they ask next, and a one-line reply.
- **More:** where to read the detail and the real code in this repo.

**Honesty note.** The repo has no SignalR, SSE or WebSocket code. The notes contain the raw SSE hub sketch and SignalR snippets as concept examples. So I never say "in my demo" for this topic. The closest real code is the RabbitMQ fan-out and outbox, which is how a server learns about an event before pushing it. Numbers (memory per connection, connection limits) are rough and must be measured. Items marked *verify* depend on the SignalR or ASP.NET Core version.

---

## 1. 🔥 Polling, long polling, SSE, WebSocket: pick one for live order tracking and justify.

**Say it:**
"For live order tracking I pick SSE, or SignalR using SSE or WebSocket under the hood. The traffic is one-way: the server pushes status changes like Packed, Shipped, Out for delivery, and the client only listens. SSE fits that exactly. It is a normal long-lived HTTP GET, it works through proxies and over HTTP/2, the browser reconnects by itself, and it sends Last-Event-ID so I can resume. WebSocket is more than I need, since I do not need the client to send frequent messages, and it is harder to scale and operate. Plain polling is fine when updates are rare or I want zero infrastructure, but at 10,000 users polling every 5 seconds that is 2,000 requests per second, mostly 'no change'. Long polling is a fallback. I also always load the current state with a normal REST call first, and then open the stream for changes, so a reconnect never leaves a gap. For a mobile app in the background, I add push notifications, because an open connection will not survive there."

**Why it's true:**

| | Polling | Long polling | SSE | WebSocket |
|---|---|---|---|---|
| Direction | Client asks | Client asks | Server to client | Both |
| Freshness | Up to N s late | Near instant | Instant | Instant |
| Cost | Many wasted calls | A request per update | One connection | One connection |
| Reconnect | n/a | Client calls again | Built in | You write it (SignalR does) |

- Orders change a few times over hours. A snapshot plus a stream is cheap. A WebSocket per order viewer is expensive when most are idle.
- Browsers limit SSE connections per origin on HTTP/1.1 (about 6). HTTP/2 multiplexes, so it is not an issue there *verify*.
- If the team uses .NET, SignalR gives groups, reconnect and transport fallback, so I would not hand-roll the hub.
- In ASP.NET Core, the SSE action just does not return. In .NET 10 there is built-in support for returning server-sent events *verify*.

```csharp
[HttpGet("orders/{id}/stream")]
public async Task Stream(int id, CancellationToken ct)
{
    Response.ContentType = "text/event-stream";
    await foreach (var evt in _tracker.SubscribeAsync(id, ct))        // channel per connection
    {
        await Response.WriteAsync($"id: {evt.Version}\ndata: {evt.Json}\n\n", ct);
        await Response.Body.FlushAsync(ct);
    }
}
// Browser: first GET /orders/42 (snapshot), then new EventSource("/orders/42/stream")
```

**Trap:** *"Why not WebSocket, everyone uses it?"* → "I do not need client to server traffic. SSE is simpler over plain HTTP and has reconnect with resume built in. If the client later needs chat or frequent commands, I switch."

**More:** [21_Real-Time-Polling-SSE-WebSocket](../../04_APIs-And-Realtime/21_Real-Time-Polling-SSE-WebSocket.md) (sections 2 to 6), [22_WebSocket-Scaling](../../04_APIs-And-Realtime/22_WebSocket-Scaling-Backplane-And-Reliability.md) (section 5 missed messages). The event source side that feeds a push layer: [2_Outbox-Pattern](../../07_Messaging/2_Outbox-Pattern.md), code [CaseCreatedDomainEventHandler.cs](../../../../CoreApplication/EC.Application/Case/Create/CaseCreatedDomainEventHandler.cs).

---

## 2. You have 4 servers and a user connected to server A. An event happens on server B. How does the user get it?

**Say it:**
"A socket lives on exactly one server, and each server only knows its own connections. So server B cannot write to the user's socket. I need a way to fan the event out to all servers. The standard answer is a backplane. Server B publishes the event to a shared channel, for example Redis pub/sub, all four servers subscribe, and each one checks its own connections. Server A finds the user and pushes it. In SignalR this is one line, `AddStackExchangeRedis`. A second option is to have the event come from a message broker, like RabbitMQ or Kafka, where every server instance has its own subscription, and each instance pushes to its local connections. At large scale I use a managed service, like Azure SignalR Service, which holds the client connections itself so my servers are stateless for connections. And because pub/sub is fire and forget, the database stays the source of truth: a user who was offline or briefly disconnected catches up with a REST call."

**Why it's true:**
- I do not track which server has which user. Broadcast and let the owner deliver. That is simpler than a user-to-server routing table, though a routing table in Redis is an option for targeted fan-out.
- Sticky sessions do not solve this. They only keep one client on one server. They do not move events between servers.
- With a broker per instance, each instance needs its own queue (an exclusive auto-delete queue or a unique consumer group), not a shared queue, or only one instance would get each event.
- Groups help: the backplane carries one message per server, and each server fans out locally to the group members.

```csharp
builder.Services.AddSignalR().AddStackExchangeRedis(redisConn, o => o.Configuration.ChannelPrefix = RedisChannel.Literal("orders"));

// any server, e.g. from a consumer of the integration event
await _hub.Clients.Group($"order-{orderId}").SendAsync("OrderUpdated", dto, ct);
```

**Trap:** *"What if the backplane goes down?"* → "Live push stops, but data is safe in the database. Clients reconnect and resync by REST. I monitor the backplane and degrade to polling if needed."

**More:** [22_WebSocket-Scaling](../../04_APIs-And-Realtime/22_WebSocket-Scaling-Backplane-And-Reliability.md) (sections 2 and 6), [1_MassTransit-RabbitMQ-Topology](../../07_Messaging/1_MassTransit-RabbitMQ-Topology.md) (fan-out: each service has its own queue, so each gets a copy). Code: [NotificationService CaseCreateHandler.cs](../../../../NotificationService/EC.NotificationService/EC.NotificationService/Handlers/CaseCreateHandler.cs) (an event consumer, the place that would call the hub).

---

## 3. What is a backplane and what are its limits?

**Say it:**
"A backplane is a shared messaging layer that connects all my server instances, so a message sent on one instance reaches clients connected to any other. In SignalR, Redis pub/sub is the common one. Its limits are important. First, it is fire and forget: Redis pub/sub does not store messages, so if a server is disconnected for a moment or a subscriber is slow, it misses the message, and nobody replays it. Second, every message goes to every server, so total backplane traffic grows with the number of servers times the message rate. Third, the Redis server is a shared dependency and a possible bottleneck or single point of failure, so I need HA. Fourth, slow subscribers get disconnected when their output buffer limit is hit, which then looks like lost messages. And it does not give me ordering guarantees across servers or delivery guarantees. So the backplane is a delivery hint, and the database or a durable log is the source of truth. If I need replay, I use Redis Streams or Kafka, or a managed service."

**Why it's true:**
- Default `client-output-buffer-limit pubsub 32mb 8mb 60`: a subscriber is dropped at 32 MB hard, or above 8 MB for 60 seconds. It reconnects and misses what was sent meanwhile.
- Pub/sub has no `maxmemory` or eviction concern, since nothing is stored. The only memory risk is the subscriber buffers.
- Redis Cluster pub/sub broadcasts to all nodes, which can be a scaling cost. Sharded pub/sub exists in newer Redis *verify SignalR support*.
- Azure SignalR Service removes the backplane from my servers, and it scales connections for me, at a cost.
- Test the failure: kill Redis during a load test and see what clients do.

```csharp
// resync hook: the backplane is best-effort, so the client recovers from the database
connection.Reconnected += async _ =>
{
    var missed = await api.GetOrderEventsAfter(orderId, lastSeenVersion);
    Apply(missed);
};
```

**Trap:** *"Can I use the backplane as my message queue?"* → "No. No persistence, no acks, no replay. It is only for fan-out of live hints."

**More:** [22_WebSocket-Scaling](../../04_APIs-And-Realtime/22_WebSocket-Scaling-Backplane-And-Reliability.md) (section 2, Redis pub/sub memory table), [5_Redis-Caching](../../03_Caching-And-CDN/5_Redis-Caching.md), [23_Kafka-Basics](../../07_Messaging/23_Kafka-Basics.md).

---

## 4. A million concurrent connections: what do you worry about (memory, file descriptors, load balancer)?

**Say it:**
"Each open connection costs memory, a file descriptor and often a buffer, so I worry about resources at every layer. Memory: even at tens of kilobytes per connection, a million connections is tens of GB across the fleet, so I spread them over many servers and measure real memory per connection, including buffers and per-connection state. File descriptors: raise the OS limit, `ulimit -n`, well above the connections per box. Ports: a load balancer opening connections to one backend IP and port is limited by about 65,000 ephemeral ports per source and destination pair, so I use multiple backend IPs or ports. Load balancer: it must support the Upgrade handshake, have long idle timeouts, since many default to 60 seconds, and enough connection capacity, so I choose an L4 or a managed L7 that supports WebSocket. Then fan-out cost: one event to a million viewers is a million writes, so I use groups, batching and notify-then-pull. And reconnect storms after a deploy, so backoff with jitter. In practice, at this size I would use a managed service or a dedicated gateway tier."

**Why it's true:**
- Do the maths with a measured number. If one server comfortably holds 50,000 connections, 1M needs about 20 servers, plus headroom for failures and deploys.
- Heartbeats cost: 1M connections pinging every 15 seconds is about 67,000 messages per second just for keepalive.
- Uneven load: connections are long-lived, so new servers stay empty until clients reconnect. Rebalance by draining old servers or using least-connections at connect time.
- Slow clients: bounded per-connection send buffers with a drop or disconnect policy.
- CPU is usually fine. Memory, sockets and fan-out dominate.

```csharp
builder.WebHost.ConfigureKestrel(o =>
{
    o.Limits.MaxConcurrentConnections = 60_000;           // cap per instance, so we shed before dying
    o.Limits.MaxConcurrentUpgradedConnections = 60_000;   // WebSocket connections are counted separately
});
builder.Services.AddSignalR(o => { o.KeepAliveInterval = TimeSpan.FromSeconds(15); o.MaximumReceiveMessageSize = 32 * 1024; });
```

**Trap:** *"Why not one huge server?"* → "A single failure drops everyone at once, and one process has socket and GC limits. Many medium servers fail in small pieces."

**More:** [22_WebSocket-Scaling](../../04_APIs-And-Realtime/22_WebSocket-Scaling-Backplane-And-Reliability.md) (sections 1, 6, 8), [3_Nginx-LoadBalancer-Proxy](../../01_Foundations/3_Nginx-LoadBalancer-Proxy.md), [24_Back-of-Envelope-Estimation](../../01_Foundations/24_Back-of-Envelope-Estimation.md).

---

## 5. Mobile clients drop and reconnect constantly. How do you avoid losing messages?

**Say it:**
"I assume the connection is unreliable and design so a dropped connection loses nothing important. The rule is: the database is the source of truth and the socket is only a hint. Every change gets an increasing id or version. The client remembers the last id it saw. On reconnect it asks REST for everything after that id, applies it, then resumes the live stream. SSE has this built in with `Last-Event-ID`. For SignalR, I do the same in the `Reconnected` handler, and newer versions have a stateful reconnect option that buffers messages for a short time *verify version*. I reconnect with exponential backoff plus jitter, so a network blip for many phones does not become a storm. For important notifications when the app is in the background, I use platform push, FCM or APNs, because the OS will kill the socket. I also make messages idempotent by id, so a message seen twice is applied once."

**Why it's true:**
- A SignalR reconnect creates a new connection id, so group memberships are lost. Re-add the client to its groups after reconnect.
- Server-side replay window: keep recent events (Redis Stream with a trim, or the DB table) long enough for typical outages, say minutes to hours, and fall back to a full refresh if the gap is larger than the window.
- Version numbers must increase per entity. Use a DB sequence or rowversion, not client time.
- Mobile networks change IPs and sleep radios, so expect frequent short disconnects. Heartbeats detect half-open connections.
- Notify-then-pull keeps payloads small: push "order 42 changed", client fetches.

```csharp
var conn = new HubConnectionBuilder()
    .WithUrl(url, o => o.AccessTokenProvider = () => Task.FromResult(tokenStore.Current))
    .WithAutomaticReconnect(new[] { TimeSpan.Zero, TimeSpan.FromSeconds(2), TimeSpan.FromSeconds(10), TimeSpan.FromSeconds(30) })
    .Build();

conn.Reconnected += async _ =>
{
    await conn.InvokeAsync("Watch", orderId);                         // rejoin the group
    var missed = await api.GetChangesAfter(orderId, lastVersion);     // catch up from the DB
    Apply(missed);
};
```

**Trap:** *"Why not queue messages per user on the server?"* → "It works, but it is a durable per-user queue, which is a lot of state. A version number plus the database already gives replay cheaply."

**More:** [22_WebSocket-Scaling](../../04_APIs-And-Realtime/22_WebSocket-Scaling-Backplane-And-Reliability.md) (sections 4 and 5), [21_Real-Time-Polling-SSE-WebSocket](../../04_APIs-And-Realtime/21_Real-Time-Polling-SSE-WebSocket.md) (SSE reconnect and Last-Event-ID), [32_Backoff-And-Jitter](../../08_HTTP-Resilience/32_Backoff-And-Jitter.md), [12_Unique-ID-Generation](../../02_Database/12_Unique-ID-Generation.md) (ordered ids).

---

## 6. How do heartbeats work and what do they detect?

**Say it:**
"A heartbeat is a small ping sent on the connection at a regular interval, with the other side expected to answer or at least keep sending something. It detects dead connections. If a phone loses signal or a laptop closes, no goodbye is sent, so the server thinks the socket is alive and keeps its memory and state. If no pong or data arrives within a timeout, the server closes the connection and cleans up. It also keeps idle connections alive through load balancers and proxies, which would otherwise drop a quiet connection after 60 seconds or so. In SignalR, the server sends a keep-alive every 15 seconds by default, and the client is considered gone if the server hears nothing for 30 seconds. The client does the same in the other direction with its server timeout. I can also build presence on this: a user is online if a heartbeat was seen recently, stored as a Redis key with a TTL."

**Why it's true:**
- A half-open TCP connection can look fine for minutes or hours. Application heartbeats find it faster than TCP keepalive defaults.
- Rule of thumb: keep-alive interval at about half the timeout, and below the shortest idle timeout on the path (load balancer, proxy, firewall).
- Cost: many connections times frequent pings is real traffic and CPU. Tune the interval, and do not set it too low.
- Too-tight timeout causes flapping on slow mobile networks. Too long keeps dead sockets around.
- Defaults to confirm for your version: KeepAliveInterval 15 s, ClientTimeoutInterval 30 s *verify*.

```csharp
builder.Services.AddSignalR(o =>
{
    o.KeepAliveInterval = TimeSpan.FromSeconds(15);     // server pings
    o.ClientTimeoutInterval = TimeSpan.FromSeconds(30); // no message from client for 30 s: close
});
// presence: Redis key with TTL, refreshed on each heartbeat or activity
await redis.StringSetAsync($"presence:{userId}", connId, TimeSpan.FromSeconds(45));
```

**Trap:** *"Does a heartbeat prove the user is active?"* → "No. It proves the connection is alive, not that the user is looking at the screen. Presence is a different, weaker signal."

**More:** [22_WebSocket-Scaling](../../04_APIs-And-Realtime/22_WebSocket-Scaling-Backplane-And-Reliability.md) (section 3, heartbeat and presence), [3_Nginx-LoadBalancer-Proxy](../../01_Foundations/3_Nginx-LoadBalancer-Proxy.md) (idle timeouts).

---

## 7. How do you authenticate a WebSocket and handle token expiry on a long-lived connection?

**Say it:**
"The browser WebSocket API cannot set an Authorization header on the handshake, so I have three options. One: a cookie, which the browser sends automatically. That works well with a BFF setup on the same site, with an Origin check for CSRF. Two: a short-lived access token in the query string, `?access_token=...`, only for the hub path. It works, but URLs get logged, so the token must be short-lived and I scrub logs. Three: connect, then send the token as the first message, and close the socket if it is invalid. That leaves a short unauthenticated window. In SignalR I read the token from the query string in `OnMessageReceived` for the hub path. Then expiry: authentication is checked once at connect, so a socket can outlive its token. I handle that by having the server close the connection when the token expires, using `CloseOnAuthenticationExpiration`, and the client reconnects with a fresh token from its token provider. I also authorize every group join, not just the connection, so a user can only watch their own orders."

**Why it's true:**
- SignalR's JS and .NET clients take an `accessTokenProvider` function, called at each connect and reconnect, so a refreshed token is used automatically.
- `CloseOnAuthenticationExpiration` exists in `HttpConnectionDispatcherOptions` for hubs *verify for your version*. Without it, you can send a periodic in-band re-auth message or force reconnect on a timer shorter than the token life.
- Query string tokens leak into proxy logs, browser history and referrer headers. Use short lifetimes and never reuse the main long-lived token.
- Always validate `Origin`, and use `wss` only.
- Revocation: a revoked user stays connected until expiry unless you push a close, so keep token lifetimes short or listen for revocation events.

```csharp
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

app.MapHub<OrderHub>("/hub", o => o.CloseOnAuthenticationExpiration = true).RequireAuthorization();

public class OrderHub : Hub
{
    public async Task Watch(int orderId)
    {
        if (!await _orders.UserCanViewAsync(Context.UserIdentifier!, orderId)) throw new HubException("Forbidden");
        await Groups.AddToGroupAsync(Context.ConnectionId, $"order-{orderId}");
    }
}
```

**Trap:** *"The token expires mid-connection. Do you just ignore it?"* → "No. Either the server closes at expiry so the client reconnects with a refreshed token, or I re-authenticate in-band. An open socket must not outlive its authorization."

**More:** [22_WebSocket-Scaling](../../04_APIs-And-Realtime/22_WebSocket-Scaling-Backplane-And-Reliability.md) (section 7, auth on WebSockets), [5_Token-Expiry-And-Refresh](../../05_Auth-And-Security/Auth/1-Browser-To-Api/5_Token-Expiry-And-Refresh.md), [1_Concept-And-Flow](../../05_Auth-And-Security/Auth/2-Browser-Bff-Api/1_Concept-And-Flow.md) (cookie via BFF), [1_Broken-Access-Control](../../05_Auth-And-Security/Security-Basics/01_Broken-Access-Control.md), [4_CSRF-And-Cookies](../../05_Auth-And-Security/Security-Basics/04_CSRF-And-Cookies.md).

---

## 8. 🧠 Deploying a new version drops all connections at once. What happens and how do you soften it?

**Say it:**
"When a server restarts, every socket on it closes, and every client reconnects at nearly the same moment. That is a reconnect storm: a spike of handshakes, token validations and database snapshot calls, which can overload the new servers or the database, and clients see errors and stale screens. To soften it I do several things. Roll out gradually: a rolling update with a small surge and zero unavailable, so only a fraction of connections drop at a time, and a readiness probe so new pods get traffic only when ready. Drain gracefully: on SIGTERM, stop accepting new connections, tell clients to reconnect, and close them in batches over some seconds, not all at once, within a long enough termination grace period. Clients reconnect with exponential backoff plus random jitter. Make reconnect cheap: avoid a heavy full-state load on each reconnect, serve the snapshot from cache, use versions so only a delta is fetched. Also keep a headroom for the surge and rate limit the handshake. For bigger systems, a managed service like Azure SignalR keeps client connections open while my app servers restart, so clients do not notice."

**Why it's true:**
- Connections are long-lived, so after a rolling deploy the new pods start empty and old ones were drained, so load is uneven for a while. Balance with least-connections and by draining in steps.
- Server side: in Kubernetes, set `terminationGracePeriodSeconds` longer than your drain time and a `preStop` hook, so the endpoint is removed from the load balancer before SIGTERM handling starts.
- Jitter matters: without it, 100,000 clients retry at 1 s, 2 s, 4 s in lockstep, and the storm repeats.
- Backward compatible hub contracts: during a rolling deploy, old clients talk to new servers and the reverse. Do not rename hub methods or change payload shape without a transition.
- Test it: kill a pod under load in staging and watch handshake rate, error rate and DB load.

```yaml
strategy:
  rollingUpdate: { maxSurge: 25%, maxUnavailable: 0 }
terminationGracePeriodSeconds: 60
```

```csharp
// client: spread the reconnects with jitter
var delays = new[] { 0, 2, 5, 10, 20, 30 }
    .Select(s => TimeSpan.FromSeconds(s + Random.Shared.NextDouble() * 3)).ToArray();
connection = new HubConnectionBuilder().WithUrl(url).WithAutomaticReconnect(delays).Build();
```

**Trap:** *"Can't you keep sticky sessions so clients return to the same server?"* → "The server is gone, so there is nothing to return to. Stickiness does not help with a restart. The answer is cheap reconnect and spreading the load."

**More:** [22_WebSocket-Scaling](../../04_APIs-And-Realtime/22_WebSocket-Scaling-Backplane-And-Reliability.md) (section 4, reconnect storms, section 1), [32_Backoff-And-Jitter](../../08_HTTP-Resilience/32_Backoff-And-Jitter.md), [37_RateLimiter-LoadShedding-429](../../08_HTTP-Resilience/37_RateLimiter-LoadShedding-429.md), [1_Docker](../../01_Foundations/1_Docker.md) and the rolling deploy answer in [01_Docker-Containers.md](01_Docker-Containers.md) Q8.

---

### Quick recall
Order tracking: snapshot over REST, then SSE for changes (one-way, auto-reconnect, Last-Event-ID), SignalR in .NET, push notifications for background mobile. A socket lives on one server, so use a backplane (Redis pub/sub) or a per-instance broker subscription, or a managed service. Backplane is fire and forget: no storage, no replay, slow subscribers are dropped, so the database is the truth. A million connections: memory, file descriptors, ephemeral ports, LB Upgrade support and idle timeout, fan-out cost, reconnect storms. Mobile: version ids, catch up by REST after reconnect, rejoin groups, backoff with jitter, platform push. Heartbeats find dead and half-open sockets and keep LBs from idling them out. WebSocket auth: cookie, short-lived query token or first-message auth, close at expiry, authorize group joins, check Origin. Deploys: rolling with readiness, graceful drain, jittered reconnect, cheap resync.

Next: Topic 18, SQL Server Depth: Indexes and Execution Plans.

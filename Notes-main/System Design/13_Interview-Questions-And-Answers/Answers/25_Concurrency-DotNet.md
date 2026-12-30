# 25. Concurrency and Multithreading in .NET: Answers

Questions: [01_Interview-Questions-By-Topic.md](../01_Interview-Questions-By-Topic.md) (Section 25)
Notes: [18_Concurrency-DotNet-Basics](../../06_DotNet-Concurrency/18_Concurrency-DotNet-Basics.md), [19_Starvation-And-Synchronization](../../06_DotNet-Concurrency/19_Concurrency-Starvation-And-Synchronization.md), [20_CancellationToken-And-Channel](../../06_DotNet-Concurrency/20_Concurrency-CancellationToken-And-Channel.md)
Related notes used below: [Redis cache stampede](../../03_Caching-And-CDN/9_Redis-Cache-Stampede.md), [Isolation levels and deadlocks](../../02_Database/4_Isolation-Levels-And-Deadlocks.md), [Rowversion](../../02_Database/5_Concurrency-Rowversion.md), [Outbox](../../07_Messaging/2_Outbox-Pattern.md), [Docker answers (graceful shutdown, GC and containers)](01_Docker-Containers.md)

**Format for every question**
- **Say it:** the spoken answer, 30 to 60 seconds, first person. Cover it and recite from memory.
- **Why it's true:** the depth behind it, in case they dig.
- **Trap:** the follow-up they ask next, and a one-line reply.
- **More:** the note and real code in this repo.

**Honest state of your repo:** you have real code for `SemaphoreSlim` (async single-flight token refresh), `ConcurrentDictionary` (the in-memory POC store), `CancellationToken` forwarded through MediatR, EF Core and `HttpClient`, and `BackgroundService` workers. You have one real `Interlocked.Increment` (a call counter in the ResiliencePoc chaos state). You have **no `Channel<T>` code** and no `Parallel.ForEachAsync`, and the notes for those are concept only. One real gap to know: `CaseController` does not take a `CancellationToken`, so the request token is not forwarded from the controller into MediatR. The OrdersController in the ResiliencePoc does it correctly. Say that honestly if asked.

---

## 1. 🔥 What actually happens at an `await`? Which thread resumes and what is `SynchronizationContext`?

**Say it:**
"The compiler rewrites an async method into a state machine, a class on the heap that stores where I am and my local variables. At an `await`, if the awaited task is already complete, execution just continues, no pause. If it is not complete, the method saves its state, registers the rest of the method as a continuation on that task, and returns to the caller. The thread is released, it is not waiting. When the I/O completes, the continuation is queued and some thread runs it. Which thread depends on the `SynchronizationContext`. In a UI app, the context captures the UI thread, so the continuation goes back to it, because only that thread may touch the screen. In classic ASP.NET the context tied the continuation to the request. ASP.NET Core has no `SynchronizationContext`, so the continuation resumes on any thread-pool thread. That is why `ConfigureAwait(false)` does nothing in an ASP.NET Core controller, and why code after an `await` may run on a different thread from the code before it."

**Why it's true:**
- The state machine is one heap allocation per async call that actually goes async. When the task has completed already (cache hit, buffered read), it takes the fast path with no allocation of continuation.
- The task is not a thread. For I/O there is no thread working at all: the OS and the network card do the waiting, completed through I/O completion ports on Windows or epoll on Linux, and a pool thread picks up the callback.
- `ExecutionContext` (AsyncLocal values, culture, the current principal) always flows across awaits. `SynchronizationContext` is a different thing and is only captured when one exists.
- With no context, `TaskScheduler.Current` is the thread pool, so continuations go to the pool queue.
- Exceptions are stored in the task and rethrown at the `await`.
- Practical consequence: never rely on thread identity across an await. Do not use `[ThreadStatic]` or `lock` state that spans an await. Use `AsyncLocal<T>` if you need ambient data.

```csharp
public async Task<decimal> GetTotalAsync(int id, CancellationToken ct)
{
    var order = await _db.Orders.FindAsync([id], ct);   // thread released here if it is not complete
    var tax   = await _taxApi.GetTaxAsync(order!, ct);  // may resume on a different thread
    return order!.Amount + tax;
}
```

**Trap:** *"Does `async` create a new thread?"* → "No. `async` only enables `await` and the state machine rewrite. A CPU loop inside an async method still runs on the calling thread."

**More:** [18_Concurrency-DotNet-Basics.md, sections 6 to 8](../../06_DotNet-Concurrency/18_Concurrency-DotNet-Basics.md) (state machine walk-through, SynchronizationContext table). Code: [ServiceTokenProvider.cs](../../../../AuthPoc/3-Api-To-Api/Demo.Worker/ServiceTokenProvider.cs) (an async method with a fast path before the first await, then a lock).

---

## 2. 🔥 Your API stops responding under load but CPU is low. Diagnose thread pool starvation.

**Say it:**
"Low CPU with high latency means the app is waiting, not working. Thread-pool starvation is a top suspect: all pool threads are blocked, usually by sync-over-async like `.Result` or `.Wait()`, or by blocking calls like `Thread.Sleep` or sync I/O, so new requests and even the continuations that would free those threads sit in the queue. The pool adds threads slowly after its minimum, roughly one or two a second, so the app seems frozen. To confirm, I look at `dotnet-counters` on `System.Runtime`: `threadpool-queue-length` growing, `threadpool-thread-count` creeping up, and `requests` stalled while CPU stays flat. Then I take stacks with `dotnet-stack report` or a `dotnet-dump` and see many threads parked in `Task.Wait`, `GetResult` or a sync DB call. The real fix is to make the path async all the way and remove the blocking calls. As emergency relief I can raise `ThreadPool.SetMinThreads`, but that hides the bug and costs memory. Before blaming the pool I also rule out the other causes of low CPU and high latency: DB locks, a slow downstream with no timeout, connection pool exhaustion, and GC pauses."

**Why it's true:**
- Evidence order: counters (queue length, thread count), then stacks (what are the threads doing), then a code search for `.Result`, `.Wait()`, `GetAwaiter().GetResult()`, `Task.Run(() => asyncCall).Wait()`.
- Starvation is self-reinforcing. Blocked threads wait for continuations. The continuations need pool threads. Pool is full. Deadlock-like stall until a timeout breaks it.
- Other low-CPU causes to separate: SQL connection pool exhausted (default max pool size 100, waits of 15 seconds then a timeout exception), `HttpClient` calls without timeout, lock contention, DB blocking chains.
- `dotnet-counters` works against a running container with the diagnostics port, or through `dotnet-monitor`. Add a custom alert on `threadpool-queue-length` to catch it earlier.
- A load test reproduces it. Run with a fake slow dependency and compare blocking vs async versions.
- Do not "fix" it with `Task.Run`. That moves work to the same pool.

```bash
dotnet-counters monitor -p <pid> System.Runtime        # threadpool-queue-length, threadpool-thread-count, cpu-usage
dotnet-stack report -p <pid>                           # many threads in Task.Wait / GetResult = starvation
```

```csharp
// Console lab from the notes: 20 blocking tasks on a pool of 4 vs 20 async delays
ThreadPool.SetMinThreads(4, 4);
await Task.WhenAll(Enumerable.Range(0, 20).Select(_ => Task.Run(() => Task.Delay(2000).Wait())));   // many seconds
await Task.WhenAll(Enumerable.Range(0, 20).Select(async _ => await Task.Delay(2000)));              // about 2 seconds
```

**Trap:** *"Why not just increase the minimum threads?"* → "It buys time and costs memory and context switches. The root cause is blocking. Under real load the pool runs out again."

**More:** [19_Concurrency-Starvation-And-Synchronization.md, section 1](../../06_DotNet-Concurrency/19_Concurrency-Starvation-And-Synchronization.md) (timeline table and lab), [Docker answers Q5](01_Docker-Containers.md) (`dotnet-counters` in containers). Code: [OrdersController.cs](../../../../ResiliencePoc/Demo.OrderApi/Demo.OrderApi/Controllers/OrdersController.cs) (fully async path with a token, the correct shape), [ResiliencePoc bulkhead note](../../08_HTTP-Resilience/35_Bulkhead-Isolation.md) (limit concurrent calls so a slow dependency cannot consume every thread).

---

## 3. Why is `.Result` / `.Wait()` dangerous, and when can it deadlock?

**Say it:**
"Two different dangers. The first is the classic deadlock. It needs two conditions together: the continuation must return to a specific captured context, and the thread that owns that context is blocked by `.Result`. The thread waits for the task, the task waits for the thread to run its continuation, and neither moves. This happens in UI apps and in old ASP.NET with a `SynchronizationContext`. ASP.NET Core has no such context, so that exact deadlock does not occur there. The second danger remains everywhere: `.Result` blocks a pool thread while it waits. Under load that causes thread-pool starvation, which looks like a deadlock from outside. Also `.Result` and `.Wait()` wrap failures in `AggregateException`, while `GetAwaiter().GetResult()` rethrows the original exception. My rule is simple: never block on async code, `await` all the way up. If I am forced to block, in an old `Main` or a constructor, I use `GetAwaiter().GetResult()` and accept the cost."

**Why it's true:**
- Remove either condition and the classic deadlock disappears: `ConfigureAwait(false)` removes the need to return to the context. `await` instead of `.Result` frees the thread.
- Library code that might be called from a UI or a legacy app should use `ConfigureAwait(false)` on its awaits, so it cannot deadlock a blocking caller.
- Blocking also hides cancellation and timeouts, because you have no async handle to cancel.
- Also dangerous: `async` lambdas passed to `Parallel.ForEach` (becomes `async void` style) and `Task.Run(async () => ...).Result`.
- In ASP.NET Core 3.0 and later, synchronous I/O on the request body is disabled by default (`AllowSynchronousIO = false`), partly to prevent this class of problem.

```csharp
// Classic deadlock (UI or legacy ASP.NET)
var x = GetDataAsync().Result;          // blocks the context thread
async Task<string> GetDataAsync() { await Task.Delay(1000); return "data"; }   // needs that thread to resume

// Correct
var x = await GetDataAsync();
```

**Trap:** *"It never deadlocked in our ASP.NET Core app, so it is fine?"* → "It will not deadlock, but it will starve the pool when load rises. It works in dev with 5 users and fails in production with 500."

**More:** [18_Concurrency-DotNet-Basics.md, section 9](../../06_DotNet-Concurrency/18_Concurrency-DotNet-Basics.md) (step table for the deadlock), [19_Concurrency-Starvation-And-Synchronization.md, section 2](../../06_DotNet-Concurrency/19_Concurrency-Starvation-And-Synchronization.md) (`.Result` vs `.Wait()` vs `GetAwaiter().GetResult()`). Code: a grep of the repo finds no `.Result` or `.Wait()` on tasks in the services, the code is async all the way (for example [CaseCreateCommandHandler.cs](../../../../CoreApplication/EC.Application/Case/Create/CaseCreateCommandHandler.cs)).

---

## 4. `ConfigureAwait(false)`: when does it matter in ASP.NET Core?

**Say it:**
"In ASP.NET Core application code, it does not matter. There is no `SynchronizationContext`, so there is nothing to return to, and the call has no effect. I do not add it to controllers, handlers or services. It matters in library code that might run in an app with a context: a shared NuGet package that a WPF, WinForms or legacy ASP.NET app can call. There, `ConfigureAwait(false)` avoids forcing continuations back to the UI thread and avoids the `.Result` deadlock for blocking callers. It also gives a small performance gain by skipping the context hop. So my rule: app code, no; reusable library, yes, on every await. Some teams add it everywhere through an analyzer for consistency. I accept either if the team is consistent."

**Why it's true:**
- `ConfigureAwait(false)` does not mean "run on another thread". It means "do not marshal back to the captured context". If there is no context, there is nothing different.
- Pitfall: after `ConfigureAwait(false)` in a library, you must not assume you are on the original context, for example do not touch UI controls afterwards.
- `ConfigureAwait(ConfigureAwaitOptions...)` was added in .NET 8 with extra options such as `SuppressThrowing` and `ForceYielding`. Verify details if asked.
- Analyzer `CA2007` flags missing `ConfigureAwait` and is usually enabled for libraries only.
- Blazor Server and Windows Forms do have a context. Console apps and ASP.NET Core do not.

```csharp
// Library method (shared package): avoid capturing the caller's context
public async Task<Stream> DownloadAsync(string url, CancellationToken ct)
{
    using var response = await _http.GetAsync(url, ct).ConfigureAwait(false);
    return await response.Content.ReadAsStreamAsync(ct).ConfigureAwait(false);
}
```

**Trap:** *"Should every await in a controller have it?"* → "No effect there. Adding it is noise, and I would not ask for it in a review of app code."

**More:** [18_Concurrency-DotNet-Basics.md, section 8](../../06_DotNet-Concurrency/18_Concurrency-DotNet-Basics.md) (table: ASP.NET Core vs old model). Code: none in the repo uses it, which is correct for application code (grep finds zero `ConfigureAwait` calls).

---

## 5. `Task` vs `ValueTask`: when to use each?

**Say it:**
"`Task` is the default. It is a class, it can be awaited many times, stored, passed around, and combined with `WhenAll`. `ValueTask` is a struct that avoids allocating a `Task` when the method often completes synchronously, for example reading from a buffer or returning a cached value. In a hot path that is called millions of times, that saves a lot of garbage. The cost is rules: you can await a `ValueTask` only once, you must not use `.Result` or `GetAwaiter().GetResult()` until it is completed, and you must not keep it and await it again later. If I need those things I call `.AsTask()`. So: `Task` by default, `ValueTask` only when I measured allocations in a hot path and the synchronous-completion case is common. Examples in the framework are `Stream.ReadAsync`, `Channel<T>.Writer.WriteAsync` and `IAsyncEnumerator.MoveNextAsync`."

**Why it's true:**
- A cached `Task.FromResult` for common values (completed tasks of `true`, `false`, small ints) already avoids some allocations, so `ValueTask` helps less than people think.
- `ValueTask<T>` can wrap either a result, a `Task<T>` or an `IValueTaskSource<T>` (pooled), which is how high-performance code gets zero allocation even for truly async completion.
- Public API choice is sticky: changing a `Task` method to `ValueTask` later is a breaking change for callers who store or combine the result. Do not switch lightly.
- Do not use `ValueTask` for `WhenAll` or fan-out without converting to tasks first.
- Analyzers: CA2012 warns about incorrect `ValueTask` use.

```csharp
public ValueTask<Product?> GetAsync(int id, CancellationToken ct)
{
    if (_cache.TryGetValue(id, out var p)) return ValueTask.FromResult<Product?>(p);   // no allocation
    return new ValueTask<Product?>(LoadAsync(id, ct));                                  // only allocates on miss
}
```

**Trap:** *"Can I await the same `ValueTask` twice?"* → "No. The result is undefined. Call `.AsTask()` if two consumers need it."

**More:** [18_Concurrency-DotNet-Basics.md, section 7](../../06_DotNet-Concurrency/18_Concurrency-DotNet-Basics.md) (cost of the state machine, fast path when already complete), [20_Concurrency-CancellationToken-And-Channel.md](../../06_DotNet-Concurrency/20_Concurrency-CancellationToken-And-Channel.md) (`Channel` writer returns `ValueTask`). Code: [DomainEventInterceptor.cs](../../../../CoreApplication/EC.Persistance/Interceptors/DomainEventInterceptor.cs) overrides a method that returns `ValueTask<InterceptionResult<int>>`, a real framework API using it.

---

## 6. `lock` vs `SemaphoreSlim` vs `Interlocked` vs `ReaderWriterLockSlim`: pick for a counter, a shared dictionary, and an async critical section.

**Say it:**
"For a counter, `Interlocked`. `count++` is three steps, read, add, write, so threads can lose updates. `Interlocked.Increment` does it as one atomic CPU instruction, no waiting. For a shared dictionary, I first reach for `ConcurrentDictionary`, which makes single operations atomic. If I need to protect a multi-step change on a normal dictionary, I use `lock` with a private object and keep the section short. `ReaderWriterLockSlim` is for read-heavy data with rare writes, but it is not async friendly and the gain is often smaller than people expect, so I measure before choosing it. For an async critical section, where I must `await` inside, `lock` does not compile, so I use `SemaphoreSlim(1,1)` with `WaitAsync` and `Release` in a `finally`. All of these work only inside one process. With several instances I need the database, an optimistic concurrency check, or a distributed lock."

**Why it's true:**

| Need | Tool | Why |
| --- | --- | --- |
| Counter, flag | `Interlocked` | Lock-free, fastest |
| Compare and swap | `Interlocked.CompareExchange` | Retry loop, no blocking |
| Multi-step sync block | `lock` (private object) | Simple, cheap when uncontended |
| Shared map | `ConcurrentDictionary` | Per-key atomic ops |
| Await inside the section | `SemaphoreSlim(1,1)` | Async wait, no thread held |
| Throttle to N | `SemaphoreSlim(N)` | Permit counter |
| Read-heavy, rare writes | `ReaderWriterLockSlim` or immutable snapshot swap | Many readers at once |

- Lock the smallest region and never call unknown code, do I/O or await inside a `lock`. Do not lock on `this`, a string or a `Type`.
- Immutable snapshot pattern: build a new dictionary, then swap the reference with `Volatile.Write` or `Interlocked.Exchange`. Readers need no lock at all. This is often better than `ReaderWriterLockSlim`.
- `SemaphoreSlim` must always `Release` in `finally`, or permits leak and everything waits forever. Prefer `WaitAsync(ct)` so waiting can be cancelled.
- Deadlock prevention: lock in a fixed global order, avoid nested locks, use timeouts.
- Across servers: `lock` does nothing. Use `UPDATE ... WHERE stock > 0`, `rowversion`, or a Redis lock with a fencing token.

```csharp
Interlocked.Increment(ref _requests);                          // counter

lock (_gate) { if (!_map.ContainsKey(k)) _map[k] = Build(k); } // short multi-step block

await _lock.WaitAsync(ct);                                     // async critical section
try { if (_token.IsExpired) _token = await _auth.GetTokenAsync(ct); }
finally { _lock.Release(); }
```

**Trap:** *"Why is `volatile` or a plain read not enough for the counter?"* → "Reads and writes are atomic for an int, but read-modify-write is not. Two threads read 5 and both write 6. Only `Interlocked` or a lock makes the whole operation atomic."

**More:** [19_Concurrency-Starvation-And-Synchronization.md, sections 3 to 7](../../06_DotNet-Concurrency/19_Concurrency-Starvation-And-Synchronization.md) (lock, Interlocked, SemaphoreSlim, ConcurrentDictionary, deadlocks), [5_Concurrency-Rowversion.md](../../02_Database/5_Concurrency-Rowversion.md) (the across-servers answer). Code: [ServiceTokenProvider.cs](../../../../AuthPoc/3-Api-To-Api/Demo.Worker/ServiceTokenProvider.cs) (`SemaphoreSlim(1,1)` async lock), [CaseStore.cs](../../../../AuthPoc/1-Browser-To-Api/Demo.Api/Demo.Api/Cases/CaseStore.cs) (`ConcurrentDictionary`), [ChaosState.cs](../../../../ResiliencePoc/Demo.OrderApi/Demo.PaymentApi/Chaos/ChaosState.cs) (`Interlocked.Increment` for a shared call counter).

---

## 7. Show a race condition in a "check then act" cache and fix it.

**Say it:**
"Check-then-act means I look at shared state, decide, then change it, and another thread changes it between my look and my change. A cache example: two requests check whether the key exists, both see it missing, both call the database, both write. Result: duplicate work, a mini stampede, and with some logic, wrong data. With a plain `Dictionary` it is worse, since concurrent writes can corrupt the structure or throw. The first fix is `ConcurrentDictionary.GetOrAdd`, which makes the check and the add one atomic operation. But the factory can still run twice, so for expensive loads I store a `Lazy<Task<T>>`. Creating the lazy is instant, and `.Value` runs the load only once for everybody. I also remove a failed entry so a transient error is not cached forever. For a cache shared across servers, I need Redis with a short lock or a request-coalescing step, because in-process protection does not cover other instances."

**Why it's true:**
- The bug needs timing luck, so it passes tests and shows up under load.
- `GetOrAdd(key, factory)` locks nothing while the factory runs. Both threads may call it. One result wins and the other is discarded.
- `Lazy<T>` with `ExecutionAndPublication` (the default) guarantees one execution. A `Lazy<Task<T>>` caches the task, including a faulted one, so evict on failure.
- Another approach: per-key `SemaphoreSlim` in a dictionary, for async single-flight. More code, more cleanup.
- For `IMemoryCache` the same issue exists with `GetOrCreateAsync`. It is not atomic for the factory either, so use the same `Lazy` or a keyed lock.
- Cache stampede at the Redis level is the same problem at larger scale. Mitigations: single-flight lock, jittered TTL, early refresh, and stale-while-revalidate.

```csharp
private readonly ConcurrentDictionary<int, Lazy<Task<Product>>> _cache = new();

public async Task<Product> GetAsync(int id, CancellationToken ct)
{
    var lazy = _cache.GetOrAdd(id, k => new Lazy<Task<Product>>(() => LoadAsync(k, CancellationToken.None)));
    try { return await lazy.Value.WaitAsync(ct); }          // caller can cancel its wait, not the shared load
    catch { _cache.TryRemove(new KeyValuePair<int, Lazy<Task<Product>>>(id, lazy)); throw; }   // do not cache failures
}
```

**Trap:** *"Why `CancellationToken.None` inside the load?"* → "The load is shared. If the first caller cancels and the load is cancelled with its token, everyone waiting gets a cancellation. Each caller cancels only its own wait."

**More:** [19_Concurrency-Starvation-And-Synchronization.md, sections 3 and 6](../../06_DotNet-Concurrency/19_Concurrency-Starvation-And-Synchronization.md) (race table, `Lazy<Task<T>>`), [9_Redis-Cache-Stampede.md](../../03_Caching-And-CDN/9_Redis-Cache-Stampede.md), [8_Redis-Basics-And-Cache-Aside.md](../../03_Caching-And-CDN/8_Redis-Basics-And-Cache-Aside.md). Code: [CachingBehavior.cs](../../../../CoreApplication/EC.Application/Caching/CachingBehavior.cs) (cache-aside in a MediatR behavior; honest limit: it has no stampede protection, so a hot key expiring lets many requests hit the DB at once).

---

## 8. `ConcurrentDictionary.GetOrAdd` with a factory: what is the catch?

**Say it:**
"The catch is that the factory is not run under a lock. `GetOrAdd` looks up the key, if it is missing it runs my factory, then tries to add the result. If two threads race, both run the factory, one add wins, and the other thread's result is thrown away. So my factory can run more than once, and it must have no side effects, or it must be cheap. If it calls a database or an API, I get duplicate calls, which is a small cache stampede. If the factory creates something disposable or does something non-repeatable like charging a card, the discarded result is a leak or a bug. The fix is to store a `Lazy<T>` or `Lazy<Task<T>>` as the value. Several lazies may be created, but only the winner's is ever run, so the expensive work happens once. Also `AddOrUpdate` has the same property, and `Count`, `ToArray` and enumeration are snapshots that take locks on all buckets, so I avoid them on hot paths."

**Why it's true:**
- Atomic here means the dictionary's own state stays correct, not that your delegate runs once.
- Related trap: reading then writing across two calls (`TryGetValue` then indexer set) is a race. Use `AddOrUpdate` or `TryUpdate` with the old value.
- Another trap: the value objects are not thread-safe because the dictionary is. `ConcurrentDictionary<int, List<string>>` still needs locking on each list.
- No eviction, so unbounded growth. A static dictionary used as a cache is a memory leak waiting for a high-cardinality key. Use `IMemoryCache` with size limits or Redis.
- Single process only. With 3 instances you have 3 caches that disagree.
- Pass state to avoid closure allocations: `GetOrAdd(key, static (k, arg) => ..., arg)` in newer .NET.

```csharp
// Factory may run twice: two DB calls
var p = _cache.GetOrAdd(id, key => LoadProduct(key));

// Run once
var lazy = _cache.GetOrAdd(id, key => new Lazy<Product>(() => LoadProduct(key)));
var p2 = lazy.Value;
```

**Trap:** *"Does `GetOrAdd` return the value from my factory?"* → "Not always. It returns the value that won the race, which may come from another thread's factory call."

**More:** [19_Concurrency-Starvation-And-Synchronization.md, section 6](../../06_DotNet-Concurrency/19_Concurrency-Starvation-And-Synchronization.md) (gotchas 1 and 2, table of other gotchas). Code: [CaseStore.cs](../../../../AuthPoc/1-Browser-To-Api/Demo.Api/Demo.Api/Cases/CaseStore.cs) (uses the indexer and `TryGetValue`, which is safe because it needs no compound logic).

---

## 9. 🔥 How do you propagate cancellation from an HTTP request through to the database call? What happens if you ignore it?

**Say it:**
"ASP.NET Core exposes `HttpContext.RequestAborted`, a token that fires when the client disconnects or times out. If I add a `CancellationToken` parameter to my action, model binding gives me that token. I then pass it down through every layer: controller, MediatR, handler, repository, EF Core `ToListAsync(ct)`, `HttpClient` calls. EF Core passes it to the SQL client, which registers a callback that sends a cancel to SQL Server, so the query actually stops. `HttpClient` aborts the connection. The awaited call then throws `OperationCanceledException`, which skips the rest of the method, and ASP.NET Core treats it as normal, no 500. If I ignore it, the client has gone but my server keeps running the query, holds a DB connection, holds locks, and burns CPU for a response nobody will read. Under load, abandoned requests pile up: retries from impatient users create more work, which slows everything, which creates more timeouts. That is a cascading failure. I also add my own timeouts with a linked token and `CancelAfter`, and I do not cancel work that must finish as a unit, like after a payment is charged and before the order is saved."

**Why it's true:**
- Cancellation is cooperative. Nothing is killed. Each layer must accept and forward the token, and cancellation stops where forwarding stops.
- I do not write `if (ct.IsCancellationRequested) return;` between calls. That cannot interrupt a call in progress, and a silent return looks like success. Forwarding the token and letting `OperationCanceledException` propagate is correct. For my own CPU loops I use `ct.ThrowIfCancellationRequested()`.
- Do not log cancellation as an error. Catch `OperationCanceledException` only where I can add meaning, and filter it out of error alerts.
- Timeout plus client cancel: `CancellationTokenSource.CreateLinkedTokenSource(requestToken)` then `CancelAfter(TimeSpan.FromSeconds(5))`.
- Critical work after a side effect: use `CancellationToken.None` or make the unit atomic with a transaction. The outbox helps, because the message and the data commit together.
- MassTransit consumers get a token on `ConsumeContext.CancellationToken`, and hosted services get `stoppingToken`. Same idea for messages and shutdown.
- Cancelling a write that already reached SQL Server rolls back the open transaction if it was not committed. After commit there is nothing to cancel, so design for idempotency.
- Honest gap in this repo: `CaseController` does not take a token and calls `_mediator.Send(cmd)` without it. The handlers, `CaseReadService` and `DomainEventInterceptor` all accept and forward a token, so the fix is only in the controller.

```csharp
[HttpGet("{id:guid}")]
public async Task<IActionResult> GetCaseById(Guid id, CancellationToken ct)        // bound to RequestAborted
{
    var result = await _mediator.Send(new GetCaseByIdQuery { Id = id }, ct);
    return result is null ? NotFound() : Ok(result);
}

// Handler -> read service -> EF: token reaches the SQL command
public Task<GetCaseQueryResponse?> GetByIdAsync(Guid id, CancellationToken ct)
    => Query().Where(c => c.Id == id).FirstOrDefaultAsync(ct);

// Own timeout combined with the request token
using var linked = CancellationTokenSource.CreateLinkedTokenSource(ct);
linked.CancelAfter(TimeSpan.FromSeconds(5));
await _paymentApi.ChargeAsync(order, linked.Token);
```

**Trap:** *"If I pass `CancellationToken.None` to `SaveChangesAsync` on purpose, is that a bug?"* → "Not if the unit of work must finish once started. I do it deliberately and add a comment, but only for the final commit, not for the whole request."

**More:** [20_Concurrency-CancellationToken-And-Channel.md, section 1](../../06_DotNet-Concurrency/20_Concurrency-CancellationToken-And-Channel.md) (callbacks, why no manual `if`, timeouts), [30_Timeouts.md](../../08_HTTP-Resilience/30_Timeouts.md). Code: [OrdersController.cs](../../../../ResiliencePoc/Demo.OrderApi/Demo.OrderApi/Controllers/OrdersController.cs) (token from the action to the payment client), [PaymentClient.cs](../../../../ResiliencePoc/Demo.OrderApi/Demo.OrderApi/Payments/PaymentClient.cs), [CaseReadService.cs](../../../../CoreApplication/EC.Persistance/CaseReadService.cs), [CachingBehavior.cs](../../../../CoreApplication/EC.Application/Caching/CachingBehavior.cs) (note `catch ... when (ex is not OperationCanceledException)`), [CaseController.cs](../../../../CoreApplication/EC.Api/EC.Api/Controllers/CaseController.cs) (the gap).

---

## 10. Producer-consumer with `Channel<T>`: bounded vs unbounded, and how does back-pressure work?

**Say it:**
"`Channel<T>` is an in-memory, thread-safe, async queue. Producers write, a consumer reads, and neither blocks a thread while it waits. A request writes a job and returns at once, and a `BackgroundService` reads and processes. Unbounded means no limit: the writer never waits. If the consumer is slower than the producers, the queue grows until the process runs out of memory. Bounded has a capacity, say 1,000. When it is full, behaviour depends on `FullMode`. `Wait` makes `WriteAsync` wait until there is space, which is back-pressure: the slowness of the consumer travels back to the producer, and the producer can then slow down or return 429 or 503. Other modes drop the oldest, the newest, or the item being written, which is fine for metrics or analytics where the latest matters. In production I choose bounded. I use `TryWrite` at the edge so a full queue turns into a fast 503 instead of a hanging request. And I know the limits: in memory only, so a crash loses queued items, and one process only. For critical work I use a durable queue or the outbox pattern."

**Why it's true:**
- Back-pressure means making the producer feel the consumer's speed instead of buffering without limit.
- Options worth setting: `SingleReader = true` and `SingleWriter = true` when true, for a faster implementation. `AllowSynchronousContinuations = false` to avoid running consumer code on the producer's thread.
- Graceful shutdown: on stop, call `Writer.Complete()`, then drain with `ReadAllAsync` until finished or the host timeout. Otherwise queued work is lost on every deploy.
- Consumer error handling: wrap each item in try/catch so one bad item does not kill the loop. Retry or dead-letter explicitly, since the channel has no retry.
- Scale the consumer by running several reader loops, or `Parallel.ForEachAsync` over `ReadAllAsync`, with a fixed degree of parallelism.
- Monitor queue length and age of the oldest item. If either grows, the consumer is too slow.
- Use for non-critical or re-creatable work (cache warming, metrics, sending a notification that can be regenerated). Payment confirmations, inventory events and anything that must not be lost belong in RabbitMQ or Service Bus with the outbox.
- Honest note: there is no `Channel<T>` code in this repo. The durable equivalent you built is the EF outbox with MassTransit.

```csharp
public sealed class JobQueue
{
    private readonly Channel<Job> _channel = Channel.CreateBounded<Job>(new BoundedChannelOptions(1000)
    {
        FullMode = BoundedChannelFullMode.Wait,    // back-pressure
        SingleReader = true,
        AllowSynchronousContinuations = false
    });

    public bool TryEnqueue(Job job) => _channel.Writer.TryWrite(job);                 // edge: full => caller returns 503
    public ValueTask EnqueueAsync(Job job, CancellationToken ct) => _channel.Writer.WriteAsync(job, ct);
    public IAsyncEnumerable<Job> ReadAllAsync(CancellationToken ct) => _channel.Reader.ReadAllAsync(ct);
    public void Complete() => _channel.Writer.Complete();
}
```

**Trap:** *"The queue is bounded at 1000 and the app restarts with 800 items inside. What happens?"* → "They are gone. That is why I only use a channel for work I can lose or regenerate. Anything else goes to a durable queue."

**More:** [20_Concurrency-CancellationToken-And-Channel.md, section 2](../../06_DotNet-Concurrency/20_Concurrency-CancellationToken-And-Channel.md) (bounded vs unbounded table, trade-offs), [2_Outbox-Pattern.md](../../07_Messaging/2_Outbox-Pattern.md), [37_RateLimiter-LoadShedding-429.md](../../08_HTTP-Resilience/37_RateLimiter-LoadShedding-429.md). Code: [ServiceRegistration.cs](../../../../CoreApplication/EC.Persistance/Registrations/ServiceRegistration.cs) (durable alternative: `AddEntityFrameworkOutbox` with `UseBusOutbox`), [Worker.cs](../../../../AuthPoc/3-Api-To-Api/Demo.Worker/Worker.cs) (`BackgroundService` loop shape that a channel reader would use).

---

## 11. `Parallel.ForEachAsync` vs `Task.WhenAll`: how do you limit concurrency to 10 calls at a time?

**Say it:**
"`Task.WhenAll` waits for tasks that I have already started. If I create 10,000 tasks first, all 10,000 calls begin at once. That can overload the downstream, exhaust sockets or ports, or trigger rate limits. It has no limit built in. `Parallel.ForEachAsync`, from .NET 6, takes an async body and a `ParallelOptions` with `MaxDegreeOfParallelism`, so at most 10 run at a time, and it also handles cancellation. For I/O fan-out, that is my first choice: `await Parallel.ForEachAsync(ids, new ParallelOptions { MaxDegreeOfParallelism = 10, CancellationToken = ct }, async (id, token) => ...)`. If I need results in order, or I like `WhenAll`, I add a `SemaphoreSlim(10)` that each task waits on before starting. Important details: `WhenAll` reports only the first exception when awaited, though all are in `task.Exception`, so I check all of them. Never share a `DbContext` across parallel iterations, because it is not thread-safe. Create a scope or use `IDbContextFactory` per iteration. And the limit of 10 should come from the downstream capacity or a measured number, not a guess."

**Why it's true:**
- Old `Parallel.ForEach` with an `async` lambda is a bug: it does not await the body, so it finishes early and exceptions are lost. Use `Parallel.ForEachAsync`.
- `Parallel.For/ForEach` is for CPU-bound work. For I/O use async. Parallelism for I/O wastes threads if the body blocks.
- `HttpClient` through `IHttpClientFactory` shares connections. `SocketsHttpHandler.MaxConnectionsPerServer` is another cap, but a semaphore or options-based limit gives me control at the right level.
- Add resilience: per-call timeout, retries with backoff, and a bulkhead (Polly) so the fan-out cannot starve other work.
- Collect results in a thread-safe way: `ConcurrentBag`, `ConcurrentDictionary`, or preallocated array indexed by position.
- Partial failure policy must be explicit: stop at first error (cancel the rest), or continue and report failures.

```csharp
var results = new ConcurrentDictionary<int, Rate>();
await Parallel.ForEachAsync(ids,
    new ParallelOptions { MaxDegreeOfParallelism = 10, CancellationToken = ct },
    async (id, token) => results[id] = await _client.GetRateAsync(id, token));

// WhenAll with a throttle
var gate = new SemaphoreSlim(10);
var tasks = ids.Select(async id =>
{
    await gate.WaitAsync(ct);
    try { return await _client.GetRateAsync(id, ct); }
    finally { gate.Release(); }
});
var rates = await Task.WhenAll(tasks);
```

**Trap:** *"`Select` with an async lambda and then `WhenAll`: does the semaphore actually limit?"* → "Yes. All 10,000 tasks are created, but only 10 pass the semaphore at a time. The rest wait cheaply without a thread. For millions of items I prefer `Parallel.ForEachAsync` or a channel so I do not create millions of tasks."

**More:** [19_Concurrency-Starvation-And-Synchronization.md, section 5](../../06_DotNet-Concurrency/19_Concurrency-Starvation-And-Synchronization.md) (`SemaphoreSlim` as a throttle), [35_Bulkhead-Isolation.md](../../08_HTTP-Resilience/35_Bulkhead-Isolation.md). Code: [PaymentClient.cs](../../../../ResiliencePoc/Demo.OrderApi/Demo.OrderApi/Payments/PaymentClient.cs) (catches `RateLimiterRejectedException` from the bulkhead configured in `Program.cs`), [ResiliencePoc Program.cs](../../../../ResiliencePoc/Demo.OrderApi/Demo.OrderApi/Program.cs). No `Parallel.ForEachAsync` in the repo, concept answer.

---

## 12. `async void`: why is it bad, and where is it unavoidable?

**Say it:**
"`async void` has no `Task`, so the caller cannot await it, cannot know when it finishes, and cannot catch its exceptions. An exception thrown inside is raised on the `SynchronizationContext`, or on a thread-pool thread if there is none, and goes unhandled, which crashes the process. In a server that means one bad background callback takes the whole app down. It also makes testing hard because a test cannot wait for it. The one place it is unavoidable is event handlers, such as a button click in WPF or WinForms, where the delegate signature returns `void`. In that case I keep the handler tiny, wrap the whole body in try/catch, and call a normal `async Task` method for the real work. Everywhere else I return `Task`."

**Why it's true:**
- Fire-and-forget via `async void` also loses `ExecutionContext` guarantees and any chance of cancellation or retry.
- Related trap: `async` lambda passed where an `Action` is expected becomes `async void` silently (for example `list.ForEach(async x => ...)` or `Parallel.ForEach(items, async i => ...)`). The compiler picks the `Action` overload.
- Unobserved task exceptions: with `async Task` that is never awaited the exception is unobserved, and since .NET 4.5 it no longer crashes the process by default, but the error is lost silently. `async void` is worse because it crashes.
- In ASP.NET Core, a controller or handler must never be `async void`. Analyzer and code-review rule.
- Test frameworks: xUnit and NUnit need `async Task` for tests. `async void` tests report success before they finish.

```csharp
// Unavoidable: event handler. Keep it a thin shell.
private async void Save_Click(object sender, EventArgs e)
{
    try { await SaveAsync(); }
    catch (Exception ex) { ShowError(ex); }     // nobody else can catch this
}
private async Task SaveAsync() { /* real work, testable, awaitable */ }
```

**Trap:** *"`items.ForEach(async x => await Save(x))` looks fine. What is wrong?"* → "`ForEach` takes an `Action`, so the lambda becomes `async void`. It returns immediately, and failures crash or vanish. Use a `foreach` with `await`, or `Task.WhenAll`."

**More:** [18_Concurrency-DotNet-Basics.md, section 7](../../06_DotNet-Concurrency/18_Concurrency-DotNet-Basics.md) ("Exceptions are stored in the Task and rethrown at await", which is what `async void` loses). Code: grep finds no `async void` in the repo.

---

## 13. 🧠 A fire-and-forget `Task.Run` inside a controller: what are the problems and what do you use instead (hosted services, queue)?

**Say it:**
"It looks like a quick way to return fast, but it has five real problems. One, scoped services die with the request: the `DbContext` or `HttpContext` captured by the lambda is disposed when the request ends, so the background code fails with object-disposed errors, or worse, uses a half-disposed object. Two, exceptions are unobserved, so failures vanish with no log, no retry. Three, the work is lost on every deploy, restart or crash, since nothing tracks it and the host does not wait for it on shutdown. Four, there is no back-pressure: a burst of requests starts unlimited background work and takes the thread pool and the database with it. Five, it uses a pool thread anyway, so it does not make the server faster, the notes show `Task.Run` in ASP.NET only moves work from one pool thread to another. What I use instead depends on how important the work is. For lightweight, loss-tolerant work: a bounded `Channel<T>` and a `BackgroundService` that creates its own scope per item. For anything that must happen, like emails for orders or events to other services: the outbox pattern, writing the message in the same transaction as the data, and a durable broker such as RabbitMQ with retries and a dead-letter queue. For scheduled or long jobs, a job framework like Hangfire or Quartz, or a worker service. The controller saves, enqueues and returns 202 or 201."

**Why it's true:**
- The correct separation: the request does the minimum that the user must wait for, then hands off durable work.
- `IServiceScopeFactory.CreateScope()` inside the worker gives it fresh scoped services and `DbContext` per message.
- Shutdown: `BackgroundService` gets `stoppingToken`, and the host waits up to `HostOptions.ShutdownTimeout`. Fire-and-forget tasks get none of this.
- Legit uses of `Task.Run` in a hosted service exist. In this repo `OnboardingParticipants/Worker.cs` wraps its loop in `Task.Run` because the loop calls blocking `Console.ReadLine`, and a blocking call at the start of `ExecuteAsync` would stop the host from finishing startup. That is a dev-only trigger, but it shows the rule: `Task.Run` is for escaping a blocking call, not for avoiding waiting on I/O.
- In this repo the durable pattern is what you built: `CaseCreatedDomainEventHandler` publishes through MassTransit with the EF outbox, so the event is stored with the case in one transaction and delivered later with retries.
- Idempotent consumers are a must because delivery is at least once.

```csharp
// BAD
[HttpPost] public IActionResult Create(OrderDto dto)
{
    var order = Save(dto);
    _ = Task.Run(() => _email.SendAsync(order.Id));   // scope disposed, exceptions lost, lost on restart
    return Ok(order.Id);
}

// GOOD: durable. Same transaction saves the order and the outbox message
[HttpPost] public async Task<IActionResult> Create(OrderDto dto, CancellationToken ct)
{
    var order = new Order(dto);
    _db.Orders.Add(order);
    await _bus.Publish(new OrderPlaced(order.Id), ct);     // EF outbox
    await _db.SaveChangesAsync(ct);
    return CreatedAtAction(nameof(Get), new { id = order.Id }, null);
}

// Loss-tolerant alternative: channel + worker with its own scope
await foreach (var job in _queue.ReadAllAsync(stoppingToken))
{
    using var scope = _scopes.CreateScope();
    var svc = scope.ServiceProvider.GetRequiredService<IEmailService>();
    try { await svc.SendAsync(job, stoppingToken); }
    catch (Exception ex) when (ex is not OperationCanceledException) { _logger.LogError(ex, "Job failed"); }
}
```

**Trap:** *"The email is not important. Can I use `Task.Run` then?"* → "Even then I want errors logged and shutdown handled, so a bounded channel and worker cost little more. For truly trivial work, fine, but with a try/catch, its own scope, and an honest comment."

**More:** [18_Concurrency-DotNet-Basics.md, section 5](../../06_DotNet-Concurrency/18_Concurrency-DotNet-Basics.md) (why `Task.Run` is pointless in ASP.NET), [20_Concurrency-CancellationToken-And-Channel.md, section 2](../../06_DotNet-Concurrency/20_Concurrency-CancellationToken-And-Channel.md), [2_Outbox-Pattern.md](../../07_Messaging/2_Outbox-Pattern.md), [4_Domain-Events.md](../../07_Messaging/4_Domain-Events.md). Code: [CaseCreatedDomainEventHandler.cs](../../../../CoreApplication/EC.Application/Case/Create/CaseCreatedDomainEventHandler.cs), [ServiceRegistration.cs](../../../../CoreApplication/EC.Persistance/Registrations/ServiceRegistration.cs), [Worker.cs (OnboardingParticipants)](../../../../OnboardingParticipants/EC.OnboardingParticipants/EC.OnboardingParticipants/Worker.cs), [Worker.cs (AuthPoc)](../../../../AuthPoc/3-Api-To-Api/Demo.Worker/Worker.cs) (`catch ... when (ex is not OperationCanceledException)` and a token-aware `Task.Delay`).

---

## 14. How do you find a memory leak or a deadlock in a running .NET service? (dotnet-dump, dotnet-counters, WinDbg)

**Say it:**
"I start with metrics, then take evidence, and only then read code. For a suspected memory leak I watch `dotnet-counters` for `gc-heap-size`, `gen-2-gc-count` and `working-set`. A steady climb after each Gen 2 GC means something holds on to objects. I take two `dotnet-gcdump` snapshots, a few minutes apart under load, and compare them: the type whose count and size keeps growing is the suspect. Then `dotnet-dump collect` and `dotnet-dump analyze`, with `dumpheap -stat` to see top types and `gcroot <address>` to see what keeps an instance alive. Typical culprits are static collections or caches with no eviction, event handlers never unsubscribed, a new `HttpClient` per request, closures that capture big objects, and timers. For a deadlock or hang, CPU is low and requests stall. I take a dump or run `dotnet-stack report`, then look at the threads: `clrstack` for each thread, and `syncblk` to see who owns which lock. A deadlock shows as two threads, each waiting on the lock the other owns. With starvation I see many threads waiting on `Task.Wait`. On Windows I can use WinDbg with SOS for the same commands, and Visual Studio can open the dump too. In containers I use `dotnet-monitor` as a sidecar, or `dotnet-counters` with the diagnostics port, since there is no tooling in the runtime image."

**Why it's true:**
- Managed memory growth can also be fragmentation or LOH, not a leak: check `loh-size` and `gen-0/1/2` sizes. Native memory leaks (unmanaged libraries, pinned buffers) show as working set growing while the GC heap stays flat.
- `dotnet-gcdump` is light and quick (managed heap only, no values). `dotnet-dump` is a full process dump that includes memory contents, so it can contain secrets and personal data. Handle and delete dumps like sensitive data.
- Tools: `dotnet-counters` (live numbers), `dotnet-trace` (CPU samples, events, allocations), `dotnet-gcdump`, `dotnet-dump`, `dotnet-stack`. Install as global tools, or run from a debug sidecar.
- Prevention is better: bounded caches, `IHttpClientFactory`, `using` and `IAsyncDisposable`, unsubscribe in `Dispose`, a memory limit alert, and a load test that runs for hours and watches the heap.
- Database deadlocks are a different tool: SQL Server deadlock graph (Extended Events `xml_deadlock_report`), where the engine kills one victim. See the isolation note.

```bash
dotnet-counters monitor -p <pid> System.Runtime          # gc-heap-size, gen-2-gc-count, working-set, loh-size
dotnet-gcdump collect -p <pid> -o before.gcdump           # then again later, compare in VS or PerfView
dotnet-dump collect -p <pid>
dotnet-dump analyze core_dump
> dumpheap -stat
> gcroot 00007f...
> clrthreads
> clrstack -all
> syncblk
```

**Trap:** *"Memory is high but not growing. Is it a leak?"* → "Not necessarily. The GC keeps memory it has already got when the machine has room. I look for growth that survives Gen 2 collections, and I check the container limit, not the host."

**More:** [Docker answers, Q5 (GC and container limits, dotnet-counters)](01_Docker-Containers.md), [19_Concurrency-Starvation-And-Synchronization.md, section 7](../../06_DotNet-Concurrency/19_Concurrency-Starvation-And-Synchronization.md) (deadlocks), [4_Isolation-Levels-And-Deadlocks.md](../../02_Database/4_Isolation-Levels-And-Deadlocks.md) (DB deadlocks), [Observability: metrics](../../09_Observability/9_Metrics.md). Code: [EC.Api Program.cs](../../../../CoreApplication/EC.Api/EC.Api/Program.cs) (`prometheus-net` `UseHttpMetrics` and `MapMetrics` give you request metrics; adding runtime metrics from `dotnet-counters` or OpenTelemetry runtime instrumentation is the next step).

---

## 15. Garbage collection: generations, LOH, and what causes long pauses in an API.

**Say it:**
"The .NET GC is generational, based on the idea that most objects die young. Gen 0 holds new objects and is collected often and cheaply. Survivors move to Gen 1, then Gen 2. A Gen 2 collection looks at the whole heap and is the expensive one. Objects of about 85,000 bytes or more go to the Large Object Heap, which is logically part of Gen 2, so it is only collected with Gen 2, and it is not compacted by default, so it can fragment. Long pauses in an API usually come from three things: lots of Gen 2 collections because of high allocation of medium-lived objects, frequent LOH allocations, such as big arrays, `MemoryStream` growth, big JSON strings, or big `List<T>` resizing, and a very large heap that is hard to scan. Another cause is a container memory limit that is too small, so the GC runs more often to stay inside it. To reduce pauses: allocate less, reuse buffers with `ArrayPool<T>`, stream instead of buffering whole payloads, pre-size collections, avoid LOH-sized temporary objects, keep concurrent background GC on, and pick the right mode: Server GC for throughput on big machines, Workstation for small containers. I measure first with `dotnet-counters`: Gen 0, 1, 2 counts, `gc-pause-time`, `time-in-gc`, `loh-size`, and `allocation-rate`."

**Why it's true:**
- Healthy ratio: Gen 0 collections far more frequent than Gen 1, Gen 1 more than Gen 2. A high Gen 2 count relative to Gen 0 is a warning.
- Background (concurrent) GC lets Gen 2 run mostly alongside the app, which reduces blocking pauses. It is on by default for Workstation GC and for Server GC in recent versions. Verify for the runtime you use.
- Server GC creates a heap and a GC thread per core and has bigger budgets. It gives higher throughput but uses more memory. In small containers, check `DOTNET_gcServer` and CPU limits.
- `GCSettings.LargeObjectHeapCompactionMode` can compact the LOH once on demand, but treat it as a workaround. Avoiding LOH allocations is the real fix.
- Common API allocation sources: `string` concatenation in loops, LINQ in hot paths, `ToList()` copies, logging with string interpolation (use message templates), boxing, and large response buffering. `System.Text.Json` streaming and `IAsyncEnumerable` reduce it.
- Pinned objects and finalizers can also cause fragmentation and delay. `GC.TryStartNoGCRegion` exists but is for special cases only.
- The GC limit inside containers: see the Docker answers (the heap hard limit defaults to 75 percent of the container limit).
- p99 latency spikes that line up with Gen 2 events in a trace are the proof. Correlate before changing settings.

```csharp
// Reuse a large buffer instead of allocating one per request (avoids LOH garbage)
var buffer = ArrayPool<byte>.Shared.Rent(1_000_000);
try { await ProcessAsync(stream, buffer, ct); }
finally { ArrayPool<byte>.Shared.Return(buffer); }

// Stream the response instead of building a huge list in memory
app.MapGet("/export", (AppDbContext db) => db.Cases.AsNoTracking().AsAsyncEnumerable());
```

```json
// runtimeconfig / env: set deliberately for the container
{ "configProperties": { "System.GC.Server": false, "System.GC.Concurrent": true } }
```

**Trap:** *"Should I call `GC.Collect()` to fix pauses?"* → "No. It forces an expensive blocking collection and usually makes things worse. I fix the allocation pattern instead."

**More:** [Docker answers, Q5 (GC heap limit in containers, Server vs Workstation)](01_Docker-Containers.md), [18_Concurrency-DotNet-Basics.md, section 7](../../06_DotNet-Concurrency/18_Concurrency-DotNet-Basics.md) (cost of state machine allocations). Code: [CaseReadService.cs](../../../../CoreApplication/EC.Persistance/CaseReadService.cs) (projection with `AsNoTracking().Select` allocates far less than loading and tracking full entities). The note set has no dedicated GC note, so this answer is from general knowledge, flagged: verify exact default GC settings for your .NET version.

---

### Quick recall
`await`: state machine saves state, thread released, continuation resumes on any pool thread in ASP.NET Core (no context). Starvation: low CPU, high latency, queue length up, blocked threads, async all the way. `.Result`: classic deadlock needs a captured context, in Core it starves the pool. `ConfigureAwait(false)`: libraries yes, app code no effect. `ValueTask`: hot path only, await once. Pick: Interlocked for counters, ConcurrentDictionary or short lock for maps, SemaphoreSlim for async sections, RWLS rarely. Check-then-act: `GetOrAdd` with `Lazy<Task<T>>`, evict failures. `GetOrAdd` factory may run twice. Cancellation: token from the action to EF and HttpClient, no manual `if`, own timeouts with linked token, not for atomic work. Channel: bounded plus `Wait` is back-pressure, in memory, so critical work goes to outbox. Limit to 10: `Parallel.ForEachAsync` with `MaxDegreeOfParallelism` or a semaphore. `async void`: only event handlers. Fire-and-forget `Task.Run`: scope disposed, lost errors, lost on restart, use outbox or channel plus worker. Leak: counters, two gcdumps, `gcroot`; deadlock: stacks and `syncblk`. GC: Gen 0/1/2, LOH at 85,000 bytes, reduce allocations and LOH, measure pause.

Next: Topic 26, Architecture: Onion, Clean, Hexagonal.

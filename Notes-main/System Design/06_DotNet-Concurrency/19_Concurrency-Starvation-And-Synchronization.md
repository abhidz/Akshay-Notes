# Concurrency: Thread Pool Starvation, Race Conditions, and Synchronization Primitives

Concept note (theory + interview prep). Follows [18_Concurrency-DotNet-Basics.md](18_Concurrency-DotNet-Basics.md).

---

## 1. Sync-over-async and thread pool starvation

**Symptom:** the app is slow and requests time out, but CPU is about 5% and the DB is fine.

**Sync-over-async** = calling async code and blocking on it:

```csharp
public Order GetOrder(int id)
{
    return _service.GetOrderAsync(id).Result;   // also .Wait(), .GetAwaiter().GetResult()
}
```
The thread is idle (the DB does the work) but it is **held**, so no other request can use it.

The pool starts with about one thread per core and adds new threads **slowly** (about 1 to 2 per second, on purpose, to avoid memory and context-switch overload).

Example: pool of 8 threads, each request blocks one for 2 seconds.

| Time | Incoming | Threads blocked | What happens |
|---|---|---|---|
| 0s | 8 requests | 8 of 8 | Pool is full |
| 0.1s | 100 more | 8 of 8 | They queue, no thread to start them |
| 1s | more | pool adds about 1 thread | A queued request takes it and also blocks |
| 2s | | first 8 finish | Long queue, timeouts start |

The continuations of awaited calls also need a pool thread, so even the work that would unblock you is stuck in the queue.

**Fix:** `await` all the way up. The same 8 threads then serve thousands of concurrent requests.

```csharp
public async Task<Order> GetOrderAsync(int id) => await _service.GetOrderAsync(id);
```

Console lab:

```csharp
ThreadPool.SetMinThreads(4, 4);
var sw = Stopwatch.StartNew();

await Task.WhenAll(Enumerable.Range(0, 20).Select(_ =>
    Task.Run(() => Task.Delay(2000).Wait())));              // BLOCKING
Console.WriteLine($"Blocking: {sw.ElapsedMilliseconds} ms"); // many seconds

sw.Restart();
await Task.WhenAll(Enumerable.Range(0, 20).Select(async _ =>
    await Task.Delay(2000)));                                // ASYNC
Console.WriteLine($"Async: {sw.ElapsedMilliseconds} ms");    // about 2 seconds
```

Interview line: "Thread pool starvation is when all pool threads are blocked, usually by sync-over-async, so new requests and the continuations that would free them sit in the queue. Symptom: high latency with low CPU. Fix: async all the way."

## 2. `.Result` vs `.Wait()` vs `.GetAwaiter().GetResult()`

All three **block the thread the same way**, so none avoids starvation.

| Call | Returns value? | If the task failed |
|---|---|---|
| `task.Result` | Yes | Throws `AggregateException` (real error in `InnerException`) |
| `task.Wait()` | No | Throws `AggregateException` |
| `task.GetAwaiter().GetResult()` | Yes | Throws the **original exception**, like `await` |

Use `.GetAwaiter().GetResult()` only when you are forced to block (old `Main`, constructor).

**`GetAwaiter()`** returns the awaiter object that `await` uses. It has 3 members:

| Member | Purpose |
|---|---|
| `IsCompleted` | Already done? (fast path) |
| `OnCompleted(callback)` | Call this when done (the continuation, `MoveNext`) |
| `GetResult()` | Get the result or throw the error |

`await` uses the awaiter without blocking (register callback and leave). `.GetAwaiter().GetResult()` uses it and blocks. Any type with a `GetAwaiter()` method is awaitable.

## 3. Race conditions and `lock`

A **race condition**: two threads touch shared data at the same time and the outcome depends on timing.

```csharp
static int stock = 1;

static bool TryBuy()
{
    if (stock > 0)     // 1. check
    {
        stock--;       // 2. act (the other thread can sneak in between)
        return true;
    }
    return false;
}
```

| Step | Thread A | Thread B | stock |
|---|---|---|---|
| 1 | checks `stock > 0`: true | | 1 |
| 2 | | checks `stock > 0`: **true** (A has not decremented yet) | 1 |
| 3 | `stock--` | | 0 |
| 4 | | `stock--` | **-1** |

Fix: `lock` makes check + act one atomic unit.

```csharp
static readonly object _gate = new();

static bool TryBuy()
{
    lock (_gate)
    {
        if (stock > 0) { stock--; return true; }
        return false;
    }
}
```

| Rule | Why |
|---|---|
| Lock on a private `readonly object`, not `this` or a string | Outside code could lock the same object |
| Keep the section short | Others wait, you serialize all threads |
| Never `await` inside `lock` | Won't compile; use `SemaphoreSlim` |
| No slow I/O inside | Lock is held while waiting on the DB |

**Limit:** `lock` works **within one process**. With 3 servers, each has its own lock in its own memory, so stock can still go negative. Use the DB (`UPDATE ... WHERE stock > 0`, rowversion from note 5) or a distributed lock.

## 4. `Interlocked`

`visits++` is not atomic. It is 3 steps: read, add 1, write.

Each thread has its own private copy of the value. If B reads before A writes, B never sees A's change:

| Time | Thread A | Thread B | A's copy | B's copy | `visits` |
|---|---|---|---|---|---|
| 1 | read | | 5 | | 5 |
| 2 | | read | 5 | 5 | 5 |
| 3 | add 1 | | 6 | 5 | 5 |
| 4 | | add 1 | 6 | 6 | 5 |
| 5 | write 6 | | | | 6 |
| 6 | | write 6 | | | **6 (should be 7)** |

Two increments happened but the value rose by 1. With 1000 threads you get about 970.

Fix: `Interlocked` does read + modify + write as one atomic CPU instruction. No lock, no waiting.

```csharp
Interlocked.Increment(ref visits);
Interlocked.Decrement(ref stock);
Interlocked.Add(ref total, 5);
Interlocked.Exchange(ref flag, 1);
```

`CompareExchange` (compare-and-swap): set to X only if the value is still Y.

```csharp
static bool TryBuy()
{
    while (true)
    {
        int current = stock;
        if (current <= 0) return false;
        if (Interlocked.CompareExchange(ref stock, current - 1, current) == current)
            return true;        // I won
        // someone changed it, retry
    }
}
```
Same idea as rowversion (optimistic concurrency), but in memory.

| | `lock` | `Interlocked` |
|---|---|---|
| Protects | Any block of code | One variable, one simple operation |
| Waiting | Others block | No blocking, retry on conflict |
| Speed | Slower | Faster |
| Use for | Multi-step logic | Counters, flags, CAS |

Also single-process only.

## 5. `SemaphoreSlim`

A counter of **permits**. A thread takes a permit to enter and gives it back when done. No permits left means wait.

Use 1: **limit concurrency** (payment gateway allows 5 parallel calls).

```csharp
static readonly SemaphoreSlim _gate = new(5);

public async Task<Result> ChargeAsync(Order order)
{
    await _gate.WaitAsync();         // waits WITHOUT blocking a thread
    try   { return await _paymentApi.ChargeAsync(order); }
    finally { _gate.Release(); }     // ALWAYS release
}
```

Use 2: **async-friendly lock** with `new SemaphoreSlim(1, 1)`. You can `await` inside.

```csharp
static readonly SemaphoreSlim _lock = new(1, 1);

await _lock.WaitAsync();
try   { if (_token.IsExpired) _token = await _authApi.GetTokenAsync(); }
finally { _lock.Release(); }
```

| | `lock` | `SemaphoreSlim` |
|---|---|---|
| `await` inside | Not allowed | Allowed |
| Waiting | Blocks a thread | `WaitAsync()` does not block |
| Count | Always 1 | Any N |

Rules: `Release()` always in `finally` (a skipped release leaks the permit, and after enough leaks everyone waits forever). Use `WaitAsync()`, not `Wait()`. Single process only.

## 6. `ConcurrentDictionary`

A plain `Dictionary` is not thread-safe. Concurrent writes can corrupt it, throw odd exceptions, or hang in an infinite loop.

```csharp
static readonly ConcurrentDictionary<int, Product> _cache = new();
var product = _cache.GetOrAdd(id, key => LoadProduct(key));
```
Individual operations are atomic: `TryAdd`, `TryGetValue`, `TryRemove`, `GetOrAdd`, `AddOrUpdate`. Reads take no lock.

```csharp
views.AddOrUpdate(productId, 1, (key, old) => old + 1);   // add or increment atomically
```

**Gotcha 1: thread-safe does not mean your logic is safe.**

```csharp
if (d.TryGetValue(k, out v))   // read
    d[k] = v + 1;              // write: another thread may have changed it in between
```
Both threads read 5, both write 6. Use `AddOrUpdate` instead.

**Gotcha 2: the `GetOrAdd` factory can run more than once.** Internally it (1) looks up the key, (2) runs the factory with **no lock held**, (3) tries to store, and if someone stored first, throws its own result away and returns theirs.

| Time | Thread A | Thread B |
|---|---|---|
| 1 | key 7 not found | key 7 not found |
| 2 | calls DB (200 ms) | calls DB (200 ms) |
| 3 | stores result: wins | store fails, result thrown away |

That is a wasted DB call (a mini cache stampede, note 9).

Fix: store a `Lazy<T>`. A `Lazy` is a recipe, not the result. Creating it is instant, and `.Value` runs the work **once** even if many threads read it.

```csharp
static readonly ConcurrentDictionary<int, Lazy<Task<Product>>> _cache = new();

public Task<Product> GetAsync(int id) =>
    _cache.GetOrAdd(id, key => new Lazy<Task<Product>>(() => LoadProductAsync(key))).Value;
```
Two recipes may be created, only one survives, so only one DB call happens.

| Other gotcha | Detail |
|---|---|
| `Count`, `ToArray`, enumeration | Snapshot, slower (locks all buckets) |
| Single process | Not shared across servers; use Redis |
| No eviction | Grows forever; use `IMemoryCache` or Redis for a real cache |

## 7. Deadlocks in code

Two threads each hold one lock and wait for the other's. Neither proceeds.

```csharp
static void Transfer(Warehouse from, Warehouse to, int qty)
{
    lock (from.Lock)
    {
        lock (to.Lock)
        {
            from.Stock -= qty;
            to.Stock   += qty;
        }
    }
}

Task.Run(() => Transfer(whA, whB, 5));   // Thread 1
Task.Run(() => Transfer(whB, whA, 3));   // Thread 2
```

| Time | Thread 1 | Thread 2 |
|---|---|---|
| 1 | locks **A** | locks **B** |
| 2 | wants B, **waits** | wants A, **waits** |
| 3 | forever | forever |

CPU is 0%, requests just hang. Rare, because it needs the timing to line up.

**4 conditions** (all needed; break one and it is gone):
1. Mutual exclusion
2. Hold and wait
3. No preemption
4. Circular wait

**Fixes**
1. **Always lock in the same order** (breaks circular wait). Most common.
   ```csharp
   var (first, second) = from.Id < to.Id ? (from, to) : (to, from);
   lock (first.Lock)
   lock (second.Lock) { ... }
   ```
   Both threads lock the lower Id first, so the second thread waits at the first lock without holding the other.
2. Timeout: `Monitor.TryEnter(lock, TimeSpan.FromSeconds(2))`.
3. Avoid nested locks.
4. Don't call unknown code (callbacks, events) while holding a lock.

Connections: the `.Result` deadlock (note 18) is the same pattern. DB deadlocks (note 4) are the same idea with row locks, and SQL Server kills one transaction as the victim.

---

## Interview one-liners

- "Thread pool starvation: all pool threads are blocked, so new work queues. Low CPU, high latency. Async all the way."
- "`.Result` / `.Wait()` wrap exceptions in `AggregateException`; `.GetAwaiter().GetResult()` rethrows the original. All block."
- "A race condition is timing-dependent outcome on shared state. `lock` makes check-then-act atomic, but only inside one process; across servers I use the database."
- "`count++` is read, add, write, so threads can interleave. `Interlocked` makes simple updates atomic with a CPU instruction."
- "`SemaphoreSlim` is a permit counter: count 1 = async-friendly lock, count N = throttle. `WaitAsync`, and `Release` in `finally`."
- "`ConcurrentDictionary` makes single operations atomic; compound logic needs `AddOrUpdate`/`GetOrAdd`. The `GetOrAdd` factory can run twice, so wrap expensive loads in `Lazy<T>`."
- "A deadlock is a circular wait. Prevent it with a consistent global lock order, small lock scopes, no nested locks, and timeouts."

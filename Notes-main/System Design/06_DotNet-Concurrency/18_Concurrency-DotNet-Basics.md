# Concurrency and Multithreading (.NET): Basics

Concept note (theory + interview prep). Topic 8 of the prep list.

---

## 1. What / Why / Purpose

- **Multithreading:** many threads run code in parallel on CPU cores (CPU-bound work).
- **Async/await:** free the thread while waiting on I/O (DB, HTTP, disk).
- **Why:** an e-commerce API serves thousands of users at once. Threads are limited (about 1 MB stack each), so blocked threads stop the app.
- **Purpose:** scalability, responsiveness, correctness of shared state.

## 2. Problem statement: 3 families of bugs

| Problem | EC example | Tools |
|---|---|---|
| Blocking / starvation | `.Result` / `.Wait()` on async, thread pool runs dry | async/await, `ConfigureAwait`, no sync-over-async |
| Race conditions | Two orders read stock = 1, both succeed, stock = -1 | `lock`, `Interlocked`, `SemaphoreSlim`, `ConcurrentDictionary` |
| Deadlocks | A holds lock 1 waits for 2, B holds 2 waits for 1 | lock ordering, async locking, `CancellationToken` |

Producer/consumer (order → background email): `Channel<T>`.

```csharp
// Starves the thread pool under load
public Order GetOrder(int id) => _orderService.GetOrderAsync(id).Result;
```

## 3. Concurrency vs Parallelism

- **Concurrency:** dealing with many tasks at once. They overlap in time, but maybe only one executes at any instant (one chef, 3 orders).
- **Parallelism:** doing many tasks at the same instant on multiple cores (3 chefs).

```csharp
// Concurrency: no thread blocked while waiting
await Task.WhenAll(GetOrderAsync(1), GetPaymentAsync(1));

// Parallelism: split CPU work across cores
Parallel.For(0, 1000, i => CalculateDiscount(i));
```

| Term | Meaning |
|---|---|
| Process | Running program with its own memory |
| Thread | Unit of execution inside a process; threads share memory (so races happen) |
| Task | .NET abstraction for "work that will complete". Not a thread |
| Async | Don't hold a thread while waiting (about I/O) |
| Blocking | Thread waits and does nothing else (`.Result`, `Thread.Sleep`) |
| CPU-bound | Limited by computation |
| I/O-bound | Limited by waiting on external systems |
| Context switch | OS swaps which thread runs on a core; has a cost |
| Thread-safe | Safe when many threads use it at once |

## 4. Why async for I/O and not for CPU work

`await` means: "this operation waits on something outside my thread, so release my thread."

- **I/O:** `await db.Orders.FindAsync(id)`. The wait happens in the network card / DB. No thread is busy, so it is released.
- **CPU:** a loop crunching numbers needs a thread and a core the whole time. There is no idle thread to free, so `await` gains nothing.
- `async` on a method does not move work anywhere. A CPU loop inside an `async` method still blocks the caller.
- Parallelism for I/O is wasteful: `Parallel.For` with 100 HTTP calls = 100 blocked threads.

| Work | Thread busy during the wait? | Right tool |
|---|---|---|
| I/O | No | `async/await` |
| CPU | Yes | Parallelism / `Task.Run` |

## 5. Why `Task.Run` is pointless in ASP.NET

- In a **UI app** there is one special UI thread. `Task.Run` moves heavy work off it to a pool thread, so the screen stays responsive.
- In **ASP.NET** the request already runs on a pool thread. `Task.Run` moves the work to another thread **of the same pool**.

Example: 4 pool threads, each request needs 2 sec CPU.

- Without `Task.Run`: 4 threads compute, request 5 waits.
- With `Task.Run`: request thread is released, but it is then used to compute queued heavy work. 4 requests x 2 sec = 8 thread-seconds must still be spent. Request 5 is accepted sooner but responses are not faster and throughput is the same, plus extra overhead.

`await HeavyCpuWork()` only compiles if the method returns a `Task`. `Task.Run` just wraps a normal method into a `Task`.

| In a controller | Use? |
|---|---|
| `await SomeIoAsync()` (DB, HTTP) | Yes, always |
| Plain call for small CPU work | Yes, normal |
| `await Task.Run(() => CpuWork())` | No, code smell |

For heavy CPU work: run inline if small, push to a background worker (`BackgroundService` + `Channel<T>`), or scale out.

---

## 6. Thread vs ThreadPool vs Task

| | What it is | Who runs it |
|---|---|---|
| Thread | A real OS thread (about 1 MB stack, slow to create) | Itself |
| ThreadPool | A small set of reusable threads; work goes into a queue, a free thread takes the next item | Runs queued work |
| Task | A job ticket: a promise of a result or error. **Not a thread** | A pool thread, or nobody (async I/O) |

```csharp
var t = new Thread(() => SendEmail());   // 10,000 emails = 10,000 threads, bad
Task<Order> task = GetOrderAsync(1);     // promise of an Order
var order = await task;                  // wait without blocking a thread
```

"I don't create threads. I create Tasks, and the ThreadPool runs them."

## 7. How async/await works internally: the state machine

**Problem:** a normal method keeps its locals on the thread's stack, and the thread can't pause mid-method and leave. We want to leave at `await` and come back later.

**State machine** = an object on the heap that stores:
1. **state**: a number saying where we stopped
2. **locals**: the variables (`id`, `order`, `tax`)

The compiler generates it. Simplified:

```csharp
async Task<decimal> GetTotalAsync(int id)
{
    var order = await FindAsync(id);        // await #1
    var tax   = await GetTaxAsync(order);   // await #2
    return order.Amount + tax;
}

class GetTotalStateMachine
{
    int state = 0; int id; Order order; decimal tax;
    Task<Order> t1; Task<decimal> t2;

    void MoveNext()   // first call, and again after each await completes
    {
        if (state == 0)
        {
            t1 = FindAsync(id);
            if (!t1.IsCompleted) { state = 1; t1.OnCompleted(MoveNext); return; } // thread leaves
            state = 1;
        }
        if (state == 1)
        {
            order = t1.Result;
            t2 = GetTaxAsync(order);
            if (!t2.IsCompleted) { state = 2; t2.OnCompleted(MoveNext); return; } // thread leaves
            state = 2;
        }
        if (state == 2)
        {
            tax = t2.Result;
            SetResult(order.Amount + tax);   // completes the Task the caller holds
        }
    }
}
```

| Moment | state | Thread |
|---|---|---|
| Call starts | 0 → 1 | Thread 1 starts `FindAsync`, saves state, **leaves** |
| DB replies | 1 | `MoveNext()` on **Thread 7**, reads `order` from the object |
| Tax API replies | 2 | `MoveNext()` on **Thread 3**, completes the Task |

- Code after `await` may run on a **different thread**.
- If the awaited task is already complete (cache hit), there is no pause (fast path).
- `async` alone does nothing; it enables `await` and triggers the rewrite.
- Cost: a small heap allocation per async call. Don't make trivial wrapper methods `async`.
- Exceptions are stored in the Task and rethrown at `await`.

Purpose: don't hold a thread while waiting; write sequential-looking code; any free thread can resume. Before async/await this was done by hand with callbacks.

## 8. SynchronizationContext and ConfigureAwait

- `ConfigureAwait` decides: after the operation completes, resume on the **same captured context/thread** (default), or on **any thread** (`ConfigureAwait(false)`).
- **Why the old model needed the same thread:** some threads are special. Like the browser main thread in Angular (only it may touch the DOM), a desktop UI thread is the only one allowed to touch the screen. Old ASP.NET also tied per-request state to a context. The runtime captured "who called me" (the SynchronizationContext) and resumed there.
- **ASP.NET Core has no SynchronizationContext.** Code after `await` resumes on any pool thread.

| Question | ASP.NET Core |
|---|---|
| Need `ConfigureAwait(false)` in controllers/services? | No, no effect |
| Does `.Result` deadlock? | No |
| Is `.Result` still bad? | Yes, blocks a pool thread, causes starvation |
| Use `ConfigureAwait(false)` where? | Shared libraries / NuGet packages (unknown caller) |

## 9. Why `.Result` deadlocks in the old model (for interviews)

Two conditions **together** cause it:
1. The continuation must return to the same thread (T1).
2. T1 is blocked by `.Result` / `.Wait()`.

```csharp
var x = GetDataAsync().Result;       // T1 blocks, waiting for the Task

async Task<string> GetDataAsync()
{
    await Task.Delay(1000);          // after this, must resume on T1
    return "data";                   // never runs
}
```

| Step | T1 | The Task |
|---|---|---|
| 1 | Hits `await`, returns the Task | Waiting 1 sec |
| 2 | `.Result`: **blocks**, waits for the Task | Waiting |
| 3 | Blocked | Done waiting, needs T1 to run `return "data"` |
| 4 | Waiting for the Task | Waiting for T1. **Deadlock** |

- With `await` instead of `.Result`, T1 is released, so no deadlock.
- Remove either condition and it is gone. In ASP.NET Core condition 1 doesn't exist, but blocking is still bad (wasted thread).
- **Rule:** never block on async. `await` all the way up.

---

## Interview one-liners

- Concurrency = dealing with many things at once; parallelism = doing many things at the same instant.
- `async/await` is about not holding a thread while waiting on I/O. It does not make code faster.
- `Task.Run` in ASP.NET swaps one pool thread for another; no benefit.
- "I don't create threads. I create Tasks, and the ThreadPool runs them."
- "`await` turns the method into a state machine: it saves state and locals, returns the thread to the pool, and resumes on any free thread when the operation completes."
- "`ConfigureAwait(false)` = don't resume on the captured context. ASP.NET Core has no SynchronizationContext, so it's not needed in app code; it's used in shared libraries."
- "`.Result` on a captured context deadlocks because the continuation needs the thread that is blocked. In ASP.NET Core it doesn't deadlock but it starves the pool, so never block on async."

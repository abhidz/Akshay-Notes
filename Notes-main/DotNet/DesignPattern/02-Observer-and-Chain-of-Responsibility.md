# 📡 Observer & ⛓️ Chain of Responsibility — Contract-Level CRUX

## 1️⃣ Observer / Pub-Sub

> A publisher **sends updates to all registered observers** whenever its state changes.

### The contract
| Role | Interface | Methods |
|------|-----------|---------|
| **Publisher** | `IObservable` | **Subscribe/Attach** (observers register themselves) · **Notify/Broadcast** (calls `Update()` on each observer) |
| **Observer** | `IObserver` | **`Update()` / `OnNotify()`** — how the observer reacts when state changes |

### Steps
1. Implement the interface/abstract class.
2. Publisher keeps a **list of observers**, calls `Update()` on each during `Notify()`.
3. Create concrete publisher + observers.
4. **Register observers** with publisher via `Subscribe()`.
5. State change in publisher → `Notify()` **automatically** informs all observers.

```csharp
public interface IObserver { void Update(string message); }
public interface IObservable { void Subscribe(IObserver o); void Notify(); }

public class PriceTicker : IObservable
{
    private readonly List<IObserver> _observers = new();
    public void Subscribe(IObserver o) => _observers.Add(o);
    public void SetPrice(decimal p) { /* state changed */ Notify(); }
    public void Notify() { foreach (var o in _observers) o.Update("Price changed"); }
}
```
**Real use:** `ProductPriceChanged` → notify cache service, search indexer, analytics. (Same idea as events/messaging — see [MassTransit Publish](../MassTransit/02-Publish-vs-Send-and-RabbitMQ-Topology.md).)

---

## 2️⃣ Chain of Responsibility

> Pass a request along a chain of handlers **until someone handles it**. Send request **only to the first handler**.

### The contract
| Part | Detail |
|------|--------|
| **Handler interface / abstract** | Contract all handlers follow |
| **Method 1 — Execute / Handle** | Encapsulates logic: *can I process this request?* If yes → process. |
| **Method 2 — Set Next** | `SetNext(IHandler next)` **or** a `NextHandler` property — links handlers into a chain |
| **Fall-through** | If **unable**, **forward to the next handler** |

### Steps
1. Implement the contract in each handler (logic in Method 1).
2. **Build the chain** using Method 2 / property.
3. **Send request to the first handler only.**
4. Each handler: handle it, or delegate to next.

```csharp
public abstract class Handler
{
    protected Handler? Next;
    public Handler SetNext(Handler next) { Next = next; return next; }
    public abstract void Handle(Request r);
}
public class ManagerApproval : Handler
{
    public override void Handle(Request r)
    {
        if (r.Amount <= 1000) Console.WriteLine("Manager approved");
        else Next?.Handle(r);                 // pass along
    }
}
```
**In .NET:** **ASP.NET Core middleware pipeline** is a Chain of Responsibility ([Middleware](../DotNet/02-Middleware.md)).

---

## ⚔️ Observer vs Chain

| | Observer | Chain |
|---|----------|-------|
| Who receives | **All** subscribers | **One** (first that handles) |
| Trigger | State change | A request |
| Remember | *Notify all* | *Pass until handled* |

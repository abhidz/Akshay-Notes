# 🏛️ SOLID Principles (Uncle Bob — Robert C. Martin)

> Principles of OOP that make code **maintainable, scalable and testable** — loosely coupled, extendable, robust.
> Without SOLID: ❌ tightly coupled · ❌ hard to test (one change affects others) · ❌ duplication · ❌ poor scalability.

| Letter | Principle | One line |
|:------:|-----------|----------|
| **S** | Single Responsibility | **One reason to change** |
| **O** | Open / Closed | Open for **extension**, closed for **modification** |
| **L** | Liskov Substitution | Child must be **substitutable** for parent |
| **I** | Interface Segregation | Small, cohesive interfaces — no forced methods |
| **D** | Dependency Inversion | Depend on **abstractions**, not concretions |

---

## 1️⃣ S — Single Responsibility Principle (SRP)

> A module (class or function) should have **one and only one reason to change**. Changes stay **localized** to the module that owns that responsibility.

### ❌ Violation — `ProcessOrder` does everything
```csharp
public void ProcessOrder(Order order)
{
    if (order.Items.Count == 0) throw new Exception("Order must have at least one item.");   // 1 validate
    decimal total = order.Items.Sum(i => i.Price * i.Quantity);                              // 2 calculate
    using var db = new AppDbContext(); db.Orders.Add(order); db.SaveChanges();               // 3 save
    Console.WriteLine($"Sending email to {order.CustomerEmail}");                            // 4 email
}
```
Changing the **email template** forces a change in `ProcessOrder`.

### ✅ After SRP — each class one job
```csharp
public class OrderService
{
    private readonly OrderValidator _validator;
    private readonly PriceCalculator _priceCalculator;
    private readonly OrderRepository _orderRepository;
    private readonly EmailService _emailService;

    public OrderService(OrderValidator v, PriceCalculator p, OrderRepository r, EmailService e)
    { _validator = v; _priceCalculator = p; _orderRepository = r; _emailService = e; }

    public void ProcessOrder(Order order)
    {
        _validator.Validate(order);
        var total = _priceCalculator.CalculateTotal(order);
        _orderRepository.Save(order);
        _emailService.SendConfirmation(order.CustomerEmail);
    }
}
```
Now the email change happens **only in `EmailService`**. *(Almost all design patterns aim to achieve SRP implicitly.)*

---

## 2️⃣ O — Open/Closed Principle (OCP)

> Add new functionality **without modifying existing code** (classes, modules, functions) — to avoid breaking working code.

### ❌ Violation
```csharp
public void ProcessPayment(string paymentType, decimal amount)
{
    if (paymentType == "CreditCard") ...
    else if (paymentType == "PayPal") ...
    else if (paymentType == "Bitcoin") ...          // new type ⇒ edit this class
    else throw new Exception("Unsupported payment method");
}
```
### ✅ Strategy via interface + DI
```csharp
public interface IPaymentProcessor { void ProcessPayment(decimal amount); }
public class CreditCardPayment : IPaymentProcessor { ... }
public class PayPalPayment     : IPaymentProcessor { ... }
public class BitcoinPayment    : IPaymentProcessor { ... }     // just add a class

public class PaymentService(IPaymentProcessor processor)
{
    public void Pay(decimal amount) => processor.ProcessPayment(amount);
}
```
- **Strategy pattern** = *defines a family of algorithms, encapsulates each, makes them interchangeable; selected at runtime without modifying the client.*
- **Observer** also achieves SRP + OCP (new observers added without modifying the subject).
- **Avoid:** switch statements on type → use **polymorphism**.

---

## 3️⃣ L — Liskov Substitution Principle (LSP)

> If a program works with a **base class**, it must also work with any **derived class** without breaking. Replace *"IS-A"* with *"is-substitutable-for"*.

- Inheritance = **IS-A** (parrot is a bird). Properties = **HAS-A** (address has city).
- **You can't *subtract*** members in inheritance → use **all** parent members; honor the **contract**.

```csharp
BaseClass b  = new ChildClass();   // ✅ valid (LSP)
ChildClass c = new BaseClass();    // ❌ compile error — needs explicit cast, then runtime error
```

### 🚩 Common LSP violations
| Violation | Why bad |
|-----------|---------|
| Override throws **`NotImplementedException`** | Runtime surprises for callers |
| Override does nothing / silently changes behavior | Breaks expectation |
| Child adds stricter preconditions / weaker postconditions | Contract changed |
| Type checks with `is` / `as` in client code | Polymorphism unreliable |

```csharp
// ❌ Square : Rectangle — setting Width also changes Height → not substitutable
public class Square : Rectangle { public override int Width { set { base.Width = base.Height = value; } } }

// ❌ ReadOnlyDocument.Save() throws NotImplementedException
```

### ✅ Fixes
- Don't use that class as a base / don't implement that interface.
- **Split interfaces** or provide meaningful defaults.
- **Composition over inheritance** — e.g. `Order` delegates shipping to `IShippingStrategy`; `PreOrder` uses a `NoShipping` strategy instead of overriding `ShipOrder()` to do nothing.
  Callers assume `ShipOrder` ships; a silent no-op breaks the contract and causes future bugs.
- Use **null-object** pattern instead of null checks.

---

## 4️⃣ I — Interface Segregation Principle (ISP)

> **Clients shouldn't be forced to depend on methods they don't use.**

- Prefer **small, cohesive interfaces** over big ones with loosely related methods.
- Big interfaces are hard to fully implement → `NotImplementedException` → violates **LSP**.

```csharp
// ❌ Fat interface
interface IWorker { void Work(); void Eat(); }          // Robot forced to implement Eat()
// ✅ Split
interface IWorkable { void Work(); }
interface IFeedable { void Eat(); }
```

---

## 5️⃣ D — Dependency Inversion Principle (DIP)

> **High-level modules** (business rules) should **not depend on low-level modules** (DB, file system, email, web APIs, clock). **Both depend on abstractions.** Abstractions shouldn't depend on details — **details depend on abstractions**.

| High-level | Low-level |
|------------|-----------|
| Business rules, process-oriented, problem-domain focused, more abstract | Implementation details; I/O (DB, file, email, APIs, config, system clock); infrastructure |

### ❌ Why `new` is problematic
- Tight coupling to a concrete class; can't **mock** → hard to unit test.
- Concrete implementations must be available at **compile time**.
- Repetitive object-creation code.

### Bad vs Good
```csharp
// ❌ Depends on detail
public void ProcessPayment(CreditCardPaymentProcessor p) { }
public SqlDataReader ListOrders(SqlParameterCollection parameters);   // leaks ADO.NET to every client
void Log(FileStream fileStream);

// ✅ Depends on abstraction
public void ProcessPayment(IPaymentProcessor p) { }
public List<Order> ListOrders(Dictionary<string,string> filters);
void Log(string message);
bool ProcessPayment(IPaymentDetails details);       // not PayPalPaymentDetails
```
- **Pass interfaces as parameters, not concrete classes.**
- **All dependencies via the constructor** → *explicit dependency principle* — no hidden surprises.
- Benefits: **swap implementations** (DB/service) without rewriting business logic; can write functional code even when dependencies aren't finished; testable.
- DIP builds on **OCP** (extend via abstractions) and **LSP** (any implementation works).

→ How to achieve DIP: [IoC / DI / Composition](03-IoC-DI-and-Composition.md).

---

## 📊 Summary table
| Principle | Promotes |
|-----------|----------|
| SRP | Small cohesive types |
| OCP | Add functionality by **adding** more (not editing) |
| LSP | Interfaces/contracts **fully honored** |
| ISP | No unwanted methods |
| DIP | **Details depend on interfaces**; change behavior by passing different dependencies |

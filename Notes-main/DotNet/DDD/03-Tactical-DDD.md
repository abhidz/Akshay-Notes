# 🧱 Tactical DDD — Entities, Value Objects, Aggregates, Services

> **Tactical DDD** = the building blocks *inside* a bounded context.
> `Entity + Value Object + Aggregate + Domain Event + Factory + Repository + Domain Service`

---

## 1️⃣ Entity vs Value Object

| | **Entity** | **Value Object (VO)** |
|---|------------|-----------------------|
| Answers | **Who am I?** | **What value am I?** |
| Identity | ✅ **Has identity (ID)**, inherent | ❌ **No identity** |
| Equality | Compared by **Id** (two objects check on Id basis) | Compared by **value** (all attributes equal — *structural*) — **not by reference** |
| Mutability | **Mutable** over lifecycle — even if values change, it's the *same* object | **Immutable** — to change, **construct a new object** |
| Lifecycle | Has its own lifecycle | Lifespan **tied to the entity** that owns it |
| DB | Usually its own table | **No table** of its own (owned/embedded in entity) |
| Examples | Customer, Order, Account | Money, Address, Email, DateRange, measurements, quantities |
| Persistence knowledge | — | **No idea about persistence & construction** |
| Interchangeable? | ❌ | ✅ Can be treated **interchangeably** |

> **Identifier + Reference ⇒ Entity** · **Structural + Reference ⇒ Value Object**
> Equality types: **(a) Identifier** — compare by Id · **(b) Reference** — same memory · **(c) Structural** — all values same.
> Most developers think *table = Entity*; DDD thinks **business object = Entity**, which *may* map to a table.

### Value Object in C#
```csharp
// A record is immutable + value-based equality out of the box ✅
public record Money(decimal Amount, string Currency);

// Or a class — you must override Equals & GetHashCode
public class Address
{
    public string Street { get; }
    public string City { get; }
    public Address(string street, string city) { Street = street; City = city; }

    public override bool Equals(object? o) => o is Address a && a.Street == Street && a.City == City;
    public override int GetHashCode() => HashCode.Combine(Street, City);
}
```
**Value Object =** *an immutable object with no identity, whose equality is determined entirely by its attributes.* **Why immutable?** Old references keep their old values; a change wouldn't silently persist for other references.

Example: *Customer id A, age 10 → age 12* = still **Customer A** (entity). A `Money(10,"USD")` → `Money(12,"USD")` = a **different** value.

---

## 2️⃣ Aggregate & Aggregate Root 🏰

> **Aggregate** = a **cluster of related entities and value objects** treated as a **single unit for consistency** — a **boundary** around things that **must remain consistent together**.
> **Aggregate Root** = the **main entity** through which **all access and modifications** to the aggregate happen — the **gatekeeper / boss**. It's **the only entity the outside world can reference** and it **protects the business rules (invariants)**.

```
Order (Aggregate Root)
 ├── OrderItem   (entity, not an aggregate on its own)
 ├── Payment
 └── ShippingAddress (value object)
```
### ❌ Without an aggregate
`OrderItem` updated directly, `Payment` updated directly, `Address` updated directly → *"anyone can change anything"* → **business rules get broken**.

### ✅ With an aggregate
Everything goes through **`Order`** (root). **One boundary protects the rule.**
Example rule: *Account balance cannot go below zero* → `account.Withdraw(1000)` (not `account.Balance = -2`).

Key points:
- **Aggregate Root is an Entity** (standard DDD definition).
- A `Comment` inside a `Post` is **an Entity but NOT an aggregate on its own** *(VERY IMPORTANT)*.
- **Repository exists per Aggregate Root** only (not per child entity).
- The *value object* concept applies to objects **within** an aggregate rather than to aggregates themselves.
- Keep aggregates **small**; reference other aggregates **by Id**.
- One transaction = one aggregate (eventual consistency between aggregates).

---

## 3️⃣ Domain Service

> Contains **domain/business logic that doesn't naturally belong to a specific Entity or Value Object.**

**Example — Loan Eligibility ("Can this customer get a loan?")**
Doesn't belong to the `Customer` entity because many **external factors** are involved (credit score, income) → create `LoanEligibilityService`.

- Business logic should live in **Entity first**; use a Domain Service **only when neither Entity nor VO can own the logic**.
- A Domain Service should usually **call entity methods** rather than directly changing entity state.

### Repository vs Domain Service
| | **Repository** | **Domain Service** |
|---|----------------|--------------------|
| Purpose | **Store / get / persist** | **Business logic** |
| Is | **Gateway between Domain and Database** — *collection-like interface for Aggregate Roots* | Domain operations |
| Misconception | "Repository = EF wrapper" ❌ | — |

---

## 4️⃣ DDD prefers **Constructor** over **Property Setter** 🔐

> *An object should never exist in an invalid state.*

### ❌ Public setters / default constructor
```csharp
var order = new Order();           // half-created
order.CustomerId = null;           // rules bypassed
account.Balance = -2;              // invalid
```
Anyone can change state → **business rules bypassed**.

### ✅ DDD approach — private setters + parameterized constructor
```csharp
public class Customer
{
    public string Name { get; private set; }

    private Customer() { }                         // for EF Core only

    public Customer(string name)                   // ← valid state from day one
    {
        if (string.IsNullOrWhiteSpace(name)) throw new ArgumentException("Name required");
        Name = name;
    }
}
```
**Why:** constructor **ensures valid state from day one** · forces required data · protects invariants · prevents misuse via public setters · *the entity controls its state*. (**Encapsulation** — see [OOP](../CleanCode/01-OOP-Abstraction-and-Encapsulation.md).)

**How does EF work then?** EF Core can still **materialize** it — it supports private constructors, private setters and backing fields. *DDD-style entities work fine with EF Core.*

---

## 5️⃣ Factory Pattern in DDD 🏭

> A **Factory** is responsible for **creating valid Domain Objects (Entity/Aggregate)** while **hiding complex creation logic**.

Use when creating an aggregate is complex — validations, default values, or child objects — and you **don't want callers to do all that manually**.

A factory can: validate items exist · create order lines · calculate total amount · set `CreatedDate`…
```csharp
var order = OrderFactory.Create(customerId, items);
// or a static factory method on the aggregate itself:
var order = Order.Start(customerId, currency);
```

---

## 6️⃣ ❓ Why **no AutoMapper** for the Order aggregate?

| Q | A |
|---|---|
| Can't we build/update the aggregate from a request DTO with AutoMapper? | **No** — `Order`, `Money`, `Address` have **private constructors**; the only way to create one is a **public static factory** (`Order.Start(...)`, `Money.Create(...)`). AutoMapper builds objects via constructors/setters by convention — it has **no concept of "call this static factory"**. |
| Mutating an existing order (e.g. add an item)? | `AddItem` isn't a plain setter — it holds **business logic** (merge duplicate lines, `EnsureDraft()` guard blocks changes once Confirmed). A mapper copying fields **bypasses** all that → **invalid aggregate**. |
| Is it just a technical limitation we can work around? | Technically maybe (`ConstructUsing`), but it's **intentional**: private ctor + static factory ensure **construction always runs validation** (currency 3 letters, qty > 0…). Routing AutoMapper through factories = more code than calling the factory directly. |
| So "never use AutoMapper in DDD"? | **No — only DTO → Domain (incoming).** For **Domain → DTO (outgoing)** there's no invariant at risk (just reading valid properties); AutoMapper is safe there, though a manual `ToResponse()` is often just as easy. |

> 🧠 **Takeaway:** The aggregate refuses to be built except through its own validated door; AutoMapper only knows the front door (public ctor/setters).

---

## 🧠 Quick recall
- **Entity = identity. VO = value, immutable, `record`.**
- **Aggregate root = gatekeeper** of the invariants; repository per root.
- **Domain Service** for logic that fits no entity (Loan Eligibility).
- **Constructors/factories > setters.** No AutoMapper into aggregates.

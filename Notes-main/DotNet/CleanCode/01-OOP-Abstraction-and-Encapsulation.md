# 🧱 OOP Pillars — Abstraction vs Encapsulation

## 1️⃣ Procedural vs Object-Oriented

| | **Procedural / structured** | **Object-Oriented** |
|---|-----------------------------|---------------------|
| Data & behavior | **Separated** | **Together** (attributes + behaviors) |
| Data | Often **global** — multiple functions can modify it; no control over who has access → **hard to test/debug** | **No global data**; access is **controlled** |

An object has two things: **attributes** (data) and **behaviors** (methods).

---

## 2️⃣ Abstraction vs Encapsulation 📱

> 📟 **Calculator analogy**
> **Abstraction** = the **buttons** (on/off, clear, keys) — what it *does*.
> **Encapsulation** = the **internal circuits & battery** — *how* it does it, hidden.

| | **Abstraction** | **Encapsulation** |
|---|-----------------|-------------------|
| Focus | **WHAT** an object does | **HOW** it does it (hides internal state) |
| Level | Solves problem at **design level** (outer look: display, keypad) | Solves problem at **implementation level** (inner working) |
| Idea | **Amplify the essential**, **eliminate the irrelevant** | **Hide data**, expose only a public interface |
| Via | Interfaces, abstract classes, methods, DI, delegates | Access modifiers, private fields + public properties, methods |
| Protects | Complexity (focus on current task) | **Data integrity** |

> *"Abstraction is the amplification of the essential (the current task) and the elimination of the irrelevant (all other tasks)."* — Robert C. Martin
> *"Focus only on what's important for the current task."* — Martin Fowler
> **All code is an abstraction — either good or bad.**
> Extracting a method is abstraction too (not just code reuse): `name.Replace(" ", "_")` → `Normalize(name)`.

---

## 3️⃣ Encapsulation techniques ✅

| Technique | Example |
|-----------|---------|
| **Private fields + public properties** | controlled access |
| **Read-only properties** | safe, view-only access |
| **`private set`** | outside can read, only the class can change |
| **Private methods** | internal logic hidden |
| **`protected`** | encapsulation within derived classes |
| **Interfaces** | expose only the necessary methods |
| **Validate in methods** | check operation is legal before saving → maintain consistency |

> Benefit: **less risk of corrupting class internals**, controlled and safe interactions.

---

## 4️⃣ Practical examples

### Encapsulation — Triangle (invariant protected)
```csharp
public class Triangle
{
    public Triangle(IReadOnlyList<int> edges)
    {
        if (edges.Count != 3) throw new Exception("Not valid");   // can never exist invalid
        Edges = edges;
    }
    public IReadOnlyList<int> Edges { get; }
}
```

### Encapsulation — Course (business rule: *inactive course ⇒ 0 students*)
```csharp
// ❌ Class not valid — anyone can set IsActive=false and NumberOfStudents=10
public bool IsActive { get; set; }
public int NumberOfStudents { get; set; }

// ✅ Encapsulated — rule enforced inside
public bool IsActive { get; private set; }
public int NumberOfStudents { get; private set; }
public void Deactivate() { IsActive = false; NumberOfStudents = 0; }
```

### Abstraction — Normalize Customer Name
```csharp
public string NormalizeCustomerName(string name)               // ✅ GOOD: stateless, one clear task
    => name.Replace(" ", "-").Trim();

public string SetCustomerData(Customer customer) { ... }       // ❌ BAD abstraction: vague, does too much
```

### Abstraction + Encapsulation — `EmailAddress` value object
```csharp
public class EmailAddress
{
    public string Value { get; }
    private EmailAddress(string value) => Value = value;       // hidden ctor

    public static EmailAddress Create(string address)          // validated entry point
    {
        // validate format…
        return new EmailAddress(address);
    }
}
```

---

## 🧠 Quick recall
- **Abstraction = WHAT (design). Encapsulation = HOW hidden (implementation).**
- Encapsulation = private state + controlled access + invariants.
- Link: [DDD tactical — constructors over setters](../DDD/03-Tactical-DDD.md).

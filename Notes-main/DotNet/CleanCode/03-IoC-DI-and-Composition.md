# 💉 DIP vs IoC vs DI — and Favor Composition over Inheritance

## 1️⃣ Three different things (don't mix them up)

| Term | What it is |
|------|-----------|
| **DIP** — Dependency Inversion **Principle** | A **design principle**: depend on abstractions |
| **IoC** — Inversion of Control | A **technique/mechanism**: *delegate control flow* — another class/container manages the **lifecycle of dependencies** (instead of you calling `new`) |
| **DI** — Dependency Injection | The **most common form of IoC**: dependencies are **supplied from outside** (usually constructor injection) |

> **DIP = the principle. IoC = the technique. DI = the most common implementation.**
> DI is also an *implicit implementation of the Strategy pattern* (swap implementations).

### Without IoC
```csharp
class ClassA { ServiceA a = new ServiceA(); ServiceB b = new ServiceB(); }
```
- ClassA has dependencies on ServiceA & ServiceB and **creates them itself** → tight coupling.
- **Hard to test in isolation** (direct references → can't mock).
- Concrete implementations needed at **compile time**.

### With IoC container
```csharp
services.AddScoped<IServiceA, ServiceA>();     // ServiceCollection manages instances
public ClassA(IServiceA a, IServiceB b) { ... }
```
→ Full detail: [Dependency Injection](../DotNet/03-Dependency-Injection.md).

---

## 2️⃣ ⭐ Favor Composition over Inheritance

> **Composition** = designing an object by **combining behaviors (objects)** rather than inheriting them. Promotes **HAS-A** relationships.
> Design types by **what they do** (functionality), not **what they are** (hierarchy).

### ❌ Inheritance gets rigid
```
Animal (Eat) → Bird (Fly) → Duck (needs Swim too!)
Penguin: needs Swim but NOT Fly → breaks the Bird hierarchy
```
Adding more behaviors makes deep trees **inflexible and hard to maintain**.

### ✅ Compose behaviors
```csharp
public interface IFlyable  { void Fly();  }
public interface ISwimmable { void Swim(); }

public class CanFly    : IFlyable   { public void Fly()  { ... } }
public class CanSwim   : ISwimmable { public void Swim() { ... } }
public class CannotFly : IFlyable   { public void Fly()  { /* nothing */ } }

public class Duck(IFlyable fly, ISwimmable swim)       // Duck HAS fly + swim behaviors
{ ... }
// Penguin = new Penguin(new CannotFly(), new CanSwim());
```

### DI and Composition are complementary
- **Composition** = design principle that *organizes functionality*.
- **DI** = tool that *supplies* the composed behaviors (constructor injection).
- Patterns that give flexibility: **Strategy, Decorator, Factory**.

### When to use composition?
| Situation | Use |
|-----------|-----|
| You foresee **many behavior variations** | ✅ Composition |
| Subclass **breaks expectations** of base | ✅ Composition |
| Behavior **varies between objects** | ✅ Composition |
| All subclasses truly share the **same behavior & contract** | Inheritance is fine |

> 🧠 *Inheritance makes code inflexible for later modification.*

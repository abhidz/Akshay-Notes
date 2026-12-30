# 🧩 Design Patterns — Cheat-Sheet

> **Design pattern** = a **reusable, time-tested solution** to a common software design problem — a **template, not finished code**.
> Don't instantiate directly / hard-wire — let patterns control object creation & communication.

## 1️⃣ Three categories

| Category | Purpose | Patterns |
|----------|---------|----------|
| 🏭 **Creational** | Control **object creation**, decouple client from concrete classes | Factory, Builder, Singleton, Prototype |
| 🧱 **Structural** | **Compose** objects/classes into larger, flexible, reusable structures | Adapter, Decorator, Facade, Composite |
| 🔄 **Behavioral** | Manage **communication & responsibility** between objects | Chain of Responsibility, Iterator, Observer, Strategy, State, Template Method, Command, Memento, Mediator |

---

## 2️⃣ ⚡ 10-second revision

| Pattern | One-liner | Crux |
|---------|-----------|------|
| **Singleton** | One instance | Only one instance, shared globally |
| **Factory** | Create object | Create objects **without knowing the concrete type**; creation hidden from client |
| **Builder** | Build object step-by-step | Complex objects, step by step (e.g. email: Smtp config → auth → connection → message → send) |
| **Prototype** | Clone object | Create based on an existing object |
| **Adapter** | Translate interface | Make **incompatible interfaces** compatible |
| **Decorator** | Add behavior | **Wrap** object, add functionality, same object + extra behavior; **no change to original class** |
| **Facade** | Hide complexity | **One simple entry point** over a complex subsystem |
| **Composite** | Tree structure | Treat **group and single object the same** (parent contains children of same type; folder/file tree) |
| **Chain of Responsibility** | Pass request | Handle request **or pass to next handler** until someone handles it |
| **Iterator** | Traverse collection | Sequential traversal **without knowing structure** |
| **Observer** | Notify all | Publisher notifies all subscribers on state change |
| **Strategy** | Switch algorithm | Swap algorithms **at runtime**; same interface, different implementations |
| **State** | Behavior by state | Object behaves differently in different states |
| **Template Method** | Fixed workflow | Skeleton fixed, **derived classes override steps** |
| **Command** | Action as object | Encapsulate a request as an object |
| **Memento** | Undo / restore | Snapshot of state |
| **Mediator** | Central communication | Everyone talks **through the mediator**; removes direct communication |

---

## 3️⃣ 🏆 Interview "WOW" — .NET examples

| .NET thing | Pattern |
|-----------|---------|
| **ASP.NET Middleware** | **Chain of Responsibility** |
| **Streams** (`BufferedStream`, `CryptoStream`) | **Decorator** (wrap a stream, add behavior) |
| **`DbProviderFactory.CreateConnection()`** | **Factory** |
| **Configuration** | **Singleton** |
| **`WebApplication.CreateBuilder`** | **Builder** |
| **DI container** (`AddScoped<IPaymentService, UpiPaymentService>`) | Swap implementation ≈ **Strategy** |
| **`ILogger`** | **Facade + Strategy** (one API, many sinks) |
| **`foreach` / `IEnumerable`** | **Iterator** |
| **UI controls** | **Composite** |
| **Events / `IObservable<T>`** | **Observer** |

---

## 4️⃣ 🔍 Patterns that look similar

| Compare | Difference |
|---------|-----------|
| **Adapter vs Decorator** | Adapter **changes** the interface (translate). Decorator **keeps** the interface and **adds** behavior. |
| **Facade vs Adapter** | Facade **simplifies** a complex subsystem (new simple API). Adapter **converts** one interface to another the client expects. |
| **Factory vs Builder** | Factory → **create** an object (one call). Builder → **assemble** a complex object **step by step**. |
| **Strategy vs State** | Strategy → **I choose** the behavior (client picks). State → **the object's state** chooses behavior (changes itself). |
| **Observer vs Chain** | Observer → **notify all** subscribers. Chain → pass along **until one handles it**. |
| **Template vs Strategy** | Template → inheritance, fixed flow with overridable steps. Strategy → composition, swap the whole algorithm. |

---

## 🧠 Quick recall
> Singleton=one · Factory=create · Builder=build · Adapter=translate · Decorator=add · Facade=hide · Composite=tree · Chain=pass · Iterator=traverse · Observer=notify · Strategy=switch · State=by state · Template=fixed workflow · Command=action object · Memento=undo · Mediator=central.

📺 Reference: *Software Architecture and Design Patterns Interview Questions* (YouTube, QuestPond).

# 🏗️ .NET Architecture (CLR, MSIL, Assembly, JIT)

> **One line:** C# → compiled to **MSIL** (platform-independent) → **CLR's JIT** turns it into machine code at runtime.

---

## 🔹 Part 1 — .NET Framework vs Core vs 5+

| | .NET Framework | .NET Core | .NET 5+ (unified) |
|---|---|---|---|
| Platform | **Windows only** (WinForms, WPF, ASP.NET MVC/WebForms) | Cross-platform (Win/Linux/macOS) | Cross-platform |
| Runtime | CLR + full framework libs | CoreCLR + CoreFX | Single runtime & library |
| Traits | Mature, but no cross-platform | Lightweight, high performance, modular (NuGet), side-by-side versioning, self-contained deploy | One platform for web, desktop, cloud, mobile (MAUI), gaming (Unity) |
| Status | Legacy | Last: **3.1 LTS** → succeeded by .NET 5 | **Current** |

**Release cadence:** **LTS = even versions** (6, 8, 10), **STS = odd versions** (5, 7, 9).
> This repo targets **net10.0** (LTS).

### C# versions (highlights)
| C# | Highlight |
|----|-----------|
| 6 | Syntax enhancements |
| 7 | Local functions, tuples |
| 8 | Nullable reference types, async streams |
| 9 | Records, init-only properties |
| 10 | Simplified syntax, readability |
| 11 | Raw string literals, list patterns, `required` members |

---

## 🔹 Part 2 — How code runs

### Execution lifecycle

```
 C# source (.cs)
      │   Step 1: Roslyn / csc.exe  (compile-time)
      ▼
 MSIL / CIL  (inside an Assembly: .dll / .exe)   ← platform independent
      │   Step 2: JIT compiler in CLR  (run-time)
      ▼
 Native machine code  →  executed by CPU
```

### 🧩 Key terms

| Term | Meaning |
|------|---------|
| **MSIL / IL / CIL** | Intermediate, OS- & hardware-independent "portable assembly language". Not human-readable (view with **ILDasm**). Enables language interoperability. |
| **CLR** (Common Language Runtime) | Runtime environment: loads assemblies, **GC**, type safety, exception handling, security, thread mgmt, JIT |
| **CTS** (Common Type System) | Rules for how types are declared/used → C# `int` and VB `Integer` both map to `System.Int32` |
| **CLS** | Subset of CTS — rules for cross-language interop |
| **BCL** (Base Class Library) | Core: strings, primitives, collections, IO, threading, DB connections |
| **FCL** (Framework Class Library) | **Superset** of BCL + UI (WinForms), Web (System.Web), Data (ADO.NET)… |
| **JIT** | Compiles IL → native code **on demand**, per method |

### 📦 Assembly (`.dll` / `.exe`)
Primary unit of deployment. Contains:

| Part | Content |
|------|---------|
| **MSIL code** | The instructions |
| **Metadata** | Types, references, versioning |
| **Manifest** | Assembly identity (name, version, culture), list of types/resources, **list of dependent assemblies** |
| **Resources** | Images, text, config |

- **`.exe`** → has `Main()`, runnable. **`.dll`** → reusable library, no `Main()`.
- **Private assembly** → one app, stored in app's folder.
- **Shared assembly** → many apps, placed in the **GAC** (Global Assembly Cache).
- **Satellite assembly** → culture-specific resources only (localization, images), non-executable.
- Assembly is loaded **only when the CLR needs it**.
- Namespaces live in assemblies; namespaces contain types (classes, interfaces, structs, enums, delegates).

---

## 🔹 Part 3 — JIT in detail

| Mode | Behaviour |
|------|-----------|
| **Normal JIT** (default) | Compiles each method **when first called**, keeps result in memory cache → later calls are fast |
| **Econo JIT** *(outdated)* | Compiles on demand, then **removes** from memory after execution |
| **Pre-JIT / Ngen.exe** *(outdated)* | Compiles the **entire assembly** ahead of time, not just used methods |

JIT happens per method → the CLR compiles the **entry point (`Main`)** first, then others as called.

### 🔁 Startup flow
1. Windows starts the CLR and hands it the app.
2. CLR **loads the executable assembly**, finds the entry point.
3. JIT compiles `Main` → execution begins.

### ✅ Benefits of IL
- Platform independence (just need a CLR)
- JIT optimization for the actual machine
- Cross-language interoperability
- GC, type safety, security services

---

## 🔹 Managed vs Unmanaged code

| | Managed | Unmanaged |
|---|---------|-----------|
| Runs under | **CLR** | **OS directly** |
| Compiled to | MSIL → machine code | Machine code directly (e.g. native C++) |
| Services | ✅ GC, exceptions, type checking | ❌ None |
| Note | Unsafe casts & uninitialized variables prevented | Pointers bypass CLR |

Managed code can call unmanaged via **P/Invoke**, `unsafe`, or interop. **MSIL itself contains no unmanaged code.**

### CLR responsibilities (3 key services)
- **A) GC** — manages unused resources
- **B) Code Access Security** — access right / safe / authenticated
- **C) IL → machine code** (JIT)

---

## 🧠 Quick recall
- C# → **MSIL** (compile time, Roslyn) → **machine code** (runtime, JIT).
- Assembly = IL + metadata + manifest + resources.
- BCL ⊂ FCL. CTS enables cross-language types.
- .NET Framework = Windows-only; .NET 5+ = unified & cross-platform.

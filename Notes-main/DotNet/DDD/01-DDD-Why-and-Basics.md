# 🎯 Domain-Driven Design (DDD) — Why & Basics

> *Merged from my two notebooks: "DDD" and "Domain Driven Design".*

## 1️⃣ What is DDD?

> **DDD = organizing software around the *business* concepts instead of technical concepts.**
> Coined by **Eric Evans** (over a decade ago): principles, patterns and processes to solve **difficult problems** — it aims to tackle **BUSINESS complexity, NOT technical complexity.**

**Before writing code, understand the business deeply and divide it correctly — that is the entire purpose of DDD.**

| Tool | Solves |
|------|--------|
| **OOP** | classes, object communication, inheritance, polymorphism |
| **SOLID** | **Maintainability** |
| **Design patterns** | **Common coding problems** |
| **DDD** | **Large business complexity** |

### Mindset shift
| Most developers think | DDD says |
|----------------------|----------|
| Architecture = **technical design** | **Architecture = business boundaries** |
| Database boundary | **Business boundary** |
| *"Let's create microservices"* ❌ | *"Let's identify domains first"* ✅ |

### Without DDD (after 5 years…)
Imagine a banking system with **300 developers, 1000+ tables**: `CustomerService`, `AccountService`, `TransactionService`, `PaymentService`, `FraudDetection`… → **business rules everywhere, nobody knows who owns what, nobody knows dependencies** → chaos.

---

## 2️⃣ Key ideas

- **Interaction with domain experts** — collaborate with the **product owner who lives and breathes the business**; **avoid speaking programmer terms** (tables, DB). **Ubiquitous Language** = common language agreed by everyone.
- **Focus on the domain, not on details** (how to persist data, how to connect services in the cloud).
- **Model a single subdomain at a time**: *"rather than doing too many things at once, do one thing at a time."* Divide & conquer.
- **Ultimate goal:** not writing code or even building software, but **solving a problem** — "clients don't want code, they want what it can give them".
- **Isolate domain logic** from other parts of the application → clean, readable, **testable** code representing the domain.
- It's **guidelines, not hard rules**.
- Bridges the gap between **experts and developers**; more about **analysis** than coding strategies.

### Problem space vs Solution space

| | **Problem space** | **Solution space** |
|---|-------------------|--------------------|
| Concept | **Domain / Subdomain** — view on the *problem* | **Bounded Context** — how you chose to *solve/organize* it |
| Example | Sales, Manage Employees | Separate code/model for each |

*Problem domain = domain + subdomains. Core domain is a subset.*

---

## 3️⃣ ⚖️ When to use / not use DDD

### ✅ Use when
- There is **business complexity** (enterprise-level applications).
- Long-lived system with lots of rules; need **maintainable, well-organized, testable** code.
- Interaction with domain experts is available.
- *"History of success with complex projects."*

### ❌ Don't use when
- App is **simple CRUD**, or complexity is **technical** (e.g. **Twitter** — the complexity is *performance and amount of data*, not business rules).
- You don't have domain-expert access.
- **Time/effort** are limited (DDD requires investment): **"Why not 100% test coverage?"** — same logic: the first ~80% effort gives most value; the remainder gives far less value for additional resources. Effort grows linearly but value doesn't → apply DDD / tests where **value is highest** (the **core domain**).

---

## 4️⃣ Layers (classic DDD)

```
Presentation   → UI / user interaction  (Web API, MVC, Razor, SPA)
Application    → Task triggered from presentation; use cases; NO business rules
Domain         → Entities, Value Objects, Enums, Logic, Exceptions  ★ most important
Infrastructure → Persistence, identity, file system, system clock → DB
```
- **Application + Domain = Business layer.**
- **Infrastructure** = facilities needed for all operations (persistence, logging & tracing).
- Dependencies point **toward the Domain**. → [Architecture styles](04-Architecture-Clean-Onion-CQRS.md).

---

## 🧠 Quick recall
- DDD = business complexity, **not** technical.
- Domain experts + Ubiquitous Language + one subdomain at a time.
- Skip for simple CRUD / technically hard (Twitter-like) systems.

# 🧩 Microservices — Basics & When to Use

> **Microservices** = an architectural style where an application is a **collection of small, loosely coupled services** that can be **developed, deployed and scaled independently**.
> `Microservices = independently deployable + independently scalable + loosely coupled`

Each service focuses on a **specific business capability**, **owns its own database** (never shared), and talks to others via **APIs or messaging**.

## 1️⃣ Monolith vs Microservices

| | **Monolith** | **Microservices** |
|---|--------------|-------------------|
| Structure | Single-tier software compiled into **one program** (e.g. one web app in one IIS) | Many services, each covering **one specific functionality** |
| DB | One shared DB | **Each service its own DB** (may be different tech/language) |
| Deploy | Everything together | **Independently (CD)** |
| Scaling | Whole app | Only the part that needs it |
| Failure | One failure can take everything down | **Fault isolation** — one service's failure doesn't impact others |
| Team | One team, shared code | **Separate teams** work in isolation |

### ✅ Benefits
- **Faster deployment & development** · **Fault isolation & resilience** · **Scalability** · easy to maintain/version/host · each can use **its own tech stack** · observable.

---

## 2️⃣ How to design — identify sub-domains

1. **Identify sub-domains** in the application (e-commerce → **User, Catalog, Payment, Order…**) — this is **Domain-Driven Design** ([Strategic DDD](../DDD/02-Strategic-DDD.md)).
2. **Each sub-domain = a separate service**, deployed independently, with its **own DB**.
3. Every service has an **endpoint**.
4. Each domain consists of multiple **bounded contexts**; each BC has an **explicit interface** to talk to others, **own contracts**, **high cohesion – single focus**.

**Rules of thumb for a service**
- Does it perform **a single task** / one distinct functionality? **If no → split** (create new MS).
- Is it **still independent**? Share **as little as possible** between MS components.
- Services **shouldn't share data/code**; only API + contracts.

### Example of splitting
Two parts of the same domain with different needs → separate: *one requires heavy transactions*, *another is read-only*.

---

## 3️⃣ 🤔 Key parameters for choosing microservices

| Question | Think |
|----------|-------|
| **Scalability** needs | Need to scale parts separately? |
| **Business complexity** | Multiple distinct functionalities? |
| **Team structure** | Multiple teams on different features? |
| **Operational overhead** | Can your team manage many services? |
| **Technology diversity** | Different tech stacks per component? |

> ⚠️ **Microservices carry massive complexity** (distributed transactions, eventual consistency, network failures, service discovery, observability). A **modular monolith** is often the better start → [DDD & Microservices](../DDD/02-Strategic-DDD.md).

---

## 4️⃣ ⚠️ Data problem — synchronization

With a **separate DB per sub-domain**, if *email changes in User sub-domain it must be reflected in Order sub-domain*, and Order needs User & Payment info.
**Solutions**
- **Duplicate entity / copy of needed data** (not the full object).
- Use an **event-based technique** (RabbitMQ, Kafka, Akka, NServiceBus): User service publishes `UserEmailChanged`, subscribers update their copy.
- Accept **eventual consistency**.

---

## 5️⃣ 🧠 Quick recall
- Independent **deploy + scale + data**.
- Split by **business sub-domain**, not by technical layer.
- Not free: choose based on **scale, complexity, teams, ops capacity**.

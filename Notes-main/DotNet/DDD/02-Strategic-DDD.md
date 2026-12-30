# 🗺️ Strategic DDD — Subdomains, Bounded Contexts & Context Maps

> **Strategic DDD** = `Sub Domain + Bounded Context + Context Map + Context Map Patterns`
> It answers: **WHERE do we draw the walls?** (Architecture decides *what's inside* the walls; technology decides *how to build* them.)

---

## 1️⃣ Sub-domains — *Business areas*

A large business splits into smaller **business areas**, each is a **Subdomain**. Example — a bank: **Customer Management, Accounts, Loans, Payments, Fraud Detection, Reporting, Employee Management**. Amazon, Netflix Recommendation Engine — same thinking.

| Type | Meaning | Rule |
|------|---------|------|
| 🥇 **Core Domain** | **Where the company earns money** — competitive advantage (*bread and butter*) | Invest the most; build in-house |
| 🥈 **Supporting Domain** | Needed but **not a differentiator** | Build simply / buy |
| 🥉 **Generic Domain** | Authentication, Email, Logging — used by almost every product | **Don't reinvent** — use off-the-shelf |

---

## 2️⃣ Bounded Context (BC) — *Business boundary*

> **A Bounded Context is a boundary where a business term has one specific meaning.**
> Same word, different meaning according to context.

### Banking example — what does **"Customer"** mean?
| Context | Customer = |
|---------|-----------|
| **Marketing** | Age, Location, Salaried or not |
| **Accounts** | Account number, Balance, Balance status |
| **Loans** | Credit score, Income, Loan liability |

**Without BC:** one shared `Customer` table with **100+ columns**, every team adding fields → nightmare.
**With BC:** each context has its **own model** (`Customer` in Marketing ≠ `Customer` in Loans), keeping the model strictly consistent **within** its bounds and not leaking outside.

- Each BC has its own **team, code base, DB schema** (ideal; in reality not always).
- **Explicit interface** to communicate with other BCs; *"Define strong boundary around each model."*
- A **domain consists of multiple bounded contexts**; each BC represents a domain function.
- ⚠️ **Most common mistake: One Database = One Domain.**

### ✅ A Bounded Context should be able to answer
- What **business capability** does it own?
- **Who owns** it?
- **What business problem** does this team own?

### Layered vs Bounded Context
| | Layered architecture | Bounded Context |
|---|---------------------|-----------------|
| View | **Vertical** — how code flows (Controller → Service → Repo → DB) | **Horizontal** — how the **business** is separated |

---

## 3️⃣ DDD & Microservices 🔗

> ❌ *"Let's create microservices"* — **100% wrong** start.
> ✅ **DDD first** → find Bounded Contexts → **then** decide microservices.

- **DDD tells you WHAT can be extracted later.** It does **not** say "create a microservice per BC".
- A **well-designed modular monolith is often a success** — many companies never need microservices.
- **One codebase / one DB** may hold **multiple contexts** working together — a perfectly valid DDD implementation.

### Why start with a Modular Monolith?
Microservices add **massive complexity**: distributed transactions, eventual consistency, network failures, service discovery, observability, independent deployments, deployment pipelines. *Distributed system complexity is much harder than monolith complexity.*

| Separate microservice **mandatory** when… |
|-------------------------------------------|
| **Different scaling** (e.g. Entity = heavy load, Reporting = light) |
| **Independent deployment** (one team ships today, another next week) |
| **Team scaling** (20 developers, different teams) |
| **Different technology** (core = .NET, Fraud team wants Python AI) |
| **Separate DB** mandatory / **fault isolation** |

> ❌ **Bad microservice design:** split by controller/repo/layers or technical things → business boundaries wrong; **code is spread** across controller, repo, entity, service.
> ✅ **Good DDD:** *"Entity module already separated from Case in the **monolith** as well."* Then extracting is easy.

### Across contexts — no shared DB!
**Do we share a database? NO.** DDD says: use **API, Events and Messaging**.
Example: Loan system needs *Customer Address* from Customer context → call API / consume `CustomerUpdated` event (via **RabbitMQ / NServiceBus / Kafka**). → "DDD and Messaging are friends" ([RabbitMQ](05-Messaging-and-RabbitMQ-for-DDD.md)).

---

## 4️⃣ Context Map — *Relationship between boundaries*

> **Bounded Context = Country · Context Map = relationship between countries.**
> A Context Map documents: **who talks to whom, who depends on whom, who is upstream, who is downstream, who owns whom, who follows whom, HOW they communicate** (REST, RabbitMQ, events, shared DB, shared model).

*"That shift from **API thinking** to **boundary & relationship thinking** is the essence of Strategic DDD."*

Most developers draw **class diagrams / context diagrams**. Architects draw **Context Maps**. Without one → later chaos.

### Upstream / Downstream
`Upstream` (supplier) → influences → `Downstream` (consumer). Example: *Customer BC calls Loan BC via REST*.

---

## 5️⃣ 🧩 Context Map Patterns

| Pattern | Meaning | Example / When |
|---------|---------|----------------|
| **Shared Kernel** | Two contexts **share a small common code/model**; shared responsibility; **both teams collaborate**, need **coordinated releases** | Order Team + Payment Team (very common during microservice integration) |
| **Customer–Supplier** | Downstream (customer) **depends on** upstream (supplier) but can **negotiate**; need **constant communication** | Billing needs something from Customer |
| **Conformist** | Downstream **just accepts** whatever upstream provides — **no negotiation**; one team is powerful | **Google decides** response format and we adopt; we can't say "please change it" |
| **Anti-Corruption Layer (ACL)** ⭐ **BIG INTERVIEW FAVORITE** | A **translator** layer protecting your domain from an ugly external model | Legacy migration, third-party integration, legacy system |
| **Open Host Service (OHS)** | Upstream provides a **stable public API for many consumers** (`GetCustomer()`, `SearchCustomer()`, `UpdateCustomer()`) | Customer service offers a public API used by many services |
| **Published Language** | A **common language/contract agreed by everyone** — every service understands it | Events such as `CustomerCreated`, `CustomerUpdated`, `PaymentProcessed` (usually JSON/XML schema) |

### 🔥 ACL — the biggest "WOW"
External service returns an **ugly structure**, our domain needs a **clean model**:
```
External API ──▶ [ ACL: translator/mapper ] ──▶ Our clean domain
```
> **"Don't pollute your domain. Create a translator."**

### Which matter most?
- **High:** Anti-Corruption Layer, Customer–Supplier, Shared Kernel
- **Medium:** Open Host Service, Published Language, Conformist

---

## 🧠 Quick recall
- **Subdomain = business area**; **BC = business boundary** where a word has ONE meaning; **Context Map = relationships**.
- **DDD first → microservices later** (modular monolith is fine).
- **Never share a DB across contexts.**
- **ACL** protects your model; **Conformist** accepts theirs.

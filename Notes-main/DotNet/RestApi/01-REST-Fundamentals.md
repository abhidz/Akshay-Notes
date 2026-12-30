# 🌐 REST Fundamentals

> **REST = REpresentational State Transfer** — an **architectural style** (invented by **Roy Thomas Fielding**), **not a standard**. Standards (HTTP, URI, JSON) are *used to implement* it.

- REST = architecture style for building **distributed systems** based on **hypermedia**, designed around **resources**.
- It's about **STATE, not behaviour**.
- REST is **protocol & format agnostic** — JSON and even HTTP are *theoretically* not part of REST.
- Used in the UI as part of its definition — *reading an online newspaper*: browser (HTTP client) → URI → server returns HTML/CSS → browser changes state → follow links… **Client changes state depending on the representation of the resource it's accessing.**

> ⚠️ **"JSON over HTTP" ≠ REST.** That's a **Web API**. Using MVC doesn't mean you're using REST. Once you implement the REST **constraints**, then your API can be called RESTful.

---

## 1️⃣ Resources & representations

| Term | Meaning |
|------|---------|
| **Resource** | Any information that can be **named**: a document, image, a service, a collection of resources, a person… Has a **URI** identifier. |
| **Representation** | A **sequence of bytes + metadata** describing the resource's current/intended state (e.g. JSON/XML) |
| **Resource state** | The actual data stored on the server |

REST components perform actions on a resource **using a representation** to capture its state, and transfer it between components.

---

## 2️⃣ The 6 constraints (5 mandatory + 1 optional)

> A **constraint** = a design decision with **positive and negative** impact.

| # | Constraint | Meaning |
|---|-----------|---------|
| 1 | **Uniform Interface** | Single technical interface shared by API and consumer: **URI + HTTP method + media types** (payload, headers, body). *(has 4 sub-constraints below)* |
| 2 | **Client–Server** | **Separation of concerns**; client & server **evolve separately** (client can be Postman, browser, console, mobile) |
| 3 | **Statelessness** | **State is contained within the request** — server stores no client session |
| 4 | **Cacheable** | Each response must **explicitly state whether it can be cached** (Cache-Control, ETag, Last-Modified, Expires) |
| 5 | **Layered System** | Client knows only the **outer-facing layer** (gateway/proxy/load balancer) |
| 6 | **Code on Demand** *(optional)* | Server can **extend client functionality** by sending code (e.g. JavaScript) |

### Uniform Interface — 4 sub-constraints
- **a. Identification of resources** — via URIs
- **b. Manipulation of resources through representations**
- **c. Self-descriptive messages** — message tells how to process it (media type)
- **d. HATEOAS** — *Hypermedia As The Engine Of Application State*
  - Hypermedia drives **how to consume and use the API**.
  - Links = hypertext; hypermedia generalizes it (images, music…).
  - Allows **self-documentation** — how to delete, where to find it.
  - Consumers can **develop the API client without knowing Postman / console**.

> Representation (+ media type) must be **sufficient to edit and delete** the resource if they have permission.

---

## 3️⃣ Richardson Maturity Model 📈

| Level | Description |
|-------|-------------|
| **0** | One URI, one verb (POST tunnel) — *waste of time* |
| **1** | Multiple **resource URIs**, still one verb — *waste of time* |
| **2** | **Correct HTTP verbs + correct status codes** ✅ (most real APIs) |
| **3** | **Hypermedia (HATEOAS)** → leads to a truly **RESTful API** |

---

## 4️⃣ MVC vs REST — controllers

```
ControllerBase → for REST APIs (JSON responses)
Controller     → adds View support (HTML pages) on top of ControllerBase
```
- **MVC controllers inherit from `ControllerBase`**, so an MVC controller is *also* an API controller at its core.
- In MVC, the framework **parses the URI and matches it to a controller action** (routing).
- Mapping: `app.MapControllers()` / attribute routing.

---

## 🧠 Quick recall
- REST = **style**, not standard. 6 constraints (5 + optional Code on Demand).
- **Stateless**: all state in the request.
- **HATEOAS** = level 3 of Richardson.
- Most "REST" APIs = **Level 2**.

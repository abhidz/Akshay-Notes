# 🏷️ Resource Naming, HTTP Verbs & Status Codes

## 1️⃣ Designing URIs for resources

| Rule | ✅ Good | ❌ Avoid |
|------|--------|---------|
| Use **nouns** (things), not actions | `/customers` | `/addcustomer` |
| Use **plurals** | `/authors` | `/author` |
| Identify one item by appending an id | `/authors/{authorId}` | — |
| Represent **hierarchy** | `/authors/{authorId}/courses` and `/authors/{authorId}/courses/{courseId}` | — |
| Be consistent | `/api/authors` | `/api/getauthors` |
| Don't reveal internals | — | DB table names, internal architecture |
| Don't combine too many concepts | — | one mega-endpoint |
| Naming reveals **intention** | — | — |

> **Principle of least astonishment** — don't surprise API consumers.

---

## 2️⃣ HTTP methods

| Verb | Purpose | Notes |
|------|---------|-------|
| **GET** | Read | Retrieval only, **never modify data** |
| **POST** | Create | Creates new resource (server assigns id) |
| **PUT** | **Replace** whole resource | Full update |
| **PATCH** | **Partial** update | Uses JsonPatchDocument ([PATCH](04-PATCH-and-JsonPatch.md)) |
| **DELETE** | Remove | Often 204 |
| **HEAD** | Same as GET but **no response body** — only headers | Check existence / metadata |
| **OPTIONS** | What's allowed on the resource | CORS preflight |

### 🔒 Safe & Idempotent ⭐

- **Safe** = read-only, doesn't alter server/resource state. (**GET, HEAD**, OPTIONS)
- **Idempotent** = calling it **many times has the same effect as once** (state after first call = state after N calls).

| Method | Safe | Idempotent |
|--------|:----:|:----------:|
| GET | ✅ | ✅ |
| HEAD | ✅ | ✅ |
| OPTIONS | ✅ | ✅ |
| PUT | ❌ | ✅ |
| DELETE | ❌ | ✅ |
| **POST** | ❌ | ❌ *(each call may create a new resource with unique id)* |
| **PATCH** | ❌ | ❌ *(may or may not be)* |

> ⚠️ **Idempotency ≠ same response body.** It's about the **same resource state** (actual data) after repeated requests.
> e.g. DELETE: 1st call → `204`, 2nd call → `404`, but server state is the same.

**POST example:** calling POST twice with the same data → two users created.
**PATCH example:** "increment age by 1": age 25 → 26 → 27. Each PATCH depends on **current state**, so repeated PATCHes have different effects → **not idempotent**. `PUT` = replace → idempotent.

---

## 3️⃣ HTTP status codes

> First digit = **class** of response.

| Range | Class | Meaning |
|-------|-------|---------|
| **1xx** | Informational | Request received, continuing |
| **2xx** | **Success** | |
| **3xx** | Redirection | |
| **4xx** | **Client error** | Client's mistake |
| **5xx** | **Server error** | Server failed on a **valid** request |

| Code | Name | Use |
|------|------|-----|
| **200** | OK | `GET`/success with body |
| **201** | Created | After POST (include `Location` header) |
| **204** | No Content | Success, nothing to return (**DELETE**, PUT) |
| **301** | Moved Permanently | |
| **400** | Bad Request | Client sent invalid data (validation) |
| **401** | Unauthorized | Not authenticated |
| **403** | Forbidden | Authenticated but no permission |
| **404** | Not Found | Resource doesn't exist |
| **405** | Method Not Allowed | e.g. POST on a GET-only endpoint |
| **406** | Not Acceptable | Media type requested (JSON) but only XML supported |
| **409** | Conflict | State conflict (duplicate, concurrency) |
| **422** | Unprocessable Entity | Validation error |
| **429** | Too Many Requests | Rate limited |
| **500** | Internal Server Error | API failed to respond to a **valid** request (availability) |

> 🚫 **Always avoid 2xx for error responses.**
> 4xx is **not** about API availability; 5xx **is**.

---

## 🧠 Quick recall
- Nouns, plural, hierarchy, no verbs in URIs.
- **GET/HEAD safe**; **PUT/DELETE idempotent**; **POST/PATCH neither**.
- 4xx = client's fault, 5xx = server's fault.

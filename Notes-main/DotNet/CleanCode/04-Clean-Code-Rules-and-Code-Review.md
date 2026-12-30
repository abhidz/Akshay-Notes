# ✨ Clean Code — Rules, Habits & Code Review

> **Clean code** = code that's **easy to read, maintain, extend and change by any developer**.
> *"Any fool can write code a computer understands; good programmers write code **humans** understand."* — Martin Fowler
> *"You are not done when it works — you are done when it's right."*
> Clean code = **no surprises** (principle of least surprise).

---

## 1️⃣ Core principles

| Principle | Meaning |
|-----------|---------|
| **DRY** — Don't Repeat Yourself | Never duplicate logic — put it in **one place** |
| **KISS** — Keep It Simple | Simplest possible solution, **no over-engineering** |
| **YAGNI** — You Aren't Gonna Need It | Don't build features until actually needed (from Extreme Programming) |
| **Favor composition over inheritance** | See [Composition](03-IoC-DI-and-Composition.md) |
| **Favor polymorphism over `switch`** | New type = add a class, no change to existing code (⇒ **OCP**) |

---

## 2️⃣ Functions 🔧

| Rule | Why |
|------|-----|
| **Small** — then smaller than that | Large function = a class with a bunch of variables/methods |
| **Do only one thing** | Identify "more than one thing" by trying to **extract** |
| **Same level of abstraction** per function | Readability |
| **Indent level max 1–2**; avoid nested structure | Simplicity |
| **Parameters: max 3, best 0** (ideally 0–2) | Easier to read/test |
| **Never pass a boolean flag** (`FunName(3,4,true)` — what does `true` mean?) | A flag means the function does **2 things** → make 2 methods |
| **Avoid negative conditions** (`if(!isNotLoggedIn)`) | Brains think faster in **positive terms** |
| **Let the reader escape early** (guard clauses) | Less nesting |
| **Avoid side effects**; those functions come in **pairs** (new/delete) | Surprise-free |
| **`switch` must have a `default` that throws** | Catch bugs **early** |
| **More small functions ≠ messier** | It's actually clearer |

---

## 3️⃣ Naming & comments 🏷️
- **Method name = verb**, never a noun. **Class = noun.**
- Good names are **half the job** — "we have to give good name, that's it!"
- **Express intent in code, not comments**: `if (person.Age > 18 && person.Age < 60)` → `if (IsAdult())`.
- *Comment can lie, code can't.* Comments **rot** — nobody maintains them. **Every comment = a failure to express in code.**
- ✅ Some good comments: regex explanations, legal, TODO (but remove stale ones).
- Unit test names say what happens: `CalculateTax_ReturnsZero_WhenIncomeIsBelowThreshold`.
- **Namespace** ≈ *chapter*.

---

## 4️⃣ TDD & unit tests (F.I.R.S.T.) ✅
- TDD = **discipline**: fail → pass → refactor ("fail and then pass: nice feeling").
- *"Not compiling" counts as a failing test*; no production code without a failing test.
- You **can't write hard-to-test code** if you follow TDD (because you write the test first).
- **FIRST:** **F**ast · **I**ndependent · **R**epeatable · **S**elf-verifying · **T**imely.
- **Clean-up cost** = same time as development → refactor continuously; "clean it and test it".

---

## 5️⃣ 🔍 Code review checklist
1. Does it **follow acceptance criteria**; unit tests passing?
2. **Variable-naming consistency**
3. Any **bad practice / anti-pattern**?
4. Good **amount of test cases**?
5. Handles **corner cases**?
6. **TODOs** and **commented-out code** removed?
7. Keep it **time-boxed** (e.g. 60 min)

**Pair programming:** two people design/code/test together; equal skill & keyboard time; "adding double developers never increases raw productivity" but improves quality; "developers don't train new developers — **our existing code will train them**."

---

## 6️⃣ ⚠️ Common C# bad practices

| ❌ Avoid | ✅ Instead |
|---------|-----------|
| `throw ex;` (resets stack trace) | `throw;` |
| `catch (Exception x)` broad catch | Catch **specific** exceptions |
| `.Result` / `.Wait()` on async — runs synchronously, **blocks UI**, no control over result | `await` all the way |
| Swallowing exceptions | Log + rethrow / handle |
| Security as an **afterthought** | Build it in **from the start** |

### 🔒 Security note — XSS
**Cross-Site Scripting (XSS):** attacker finds a way to run scripts on a target website. Works best when the app **accepts, processes and uses input without checking**. → Validate/encode input & output ([Validation](../RestApi/05-Validation.md)).

---

## 🧠 Quick recall
- **DRY · KISS · YAGNI.**
- Functions: small, one thing, ≤3 params, no boolean flags.
- Names > comments. Polymorphism > switch.
- TDD + FIRST. Review: naming, tests, corner cases, TODOs.

# 🔑 Keys, Relationships & Normalization

## 1️⃣ Keys

| Key | Meaning |
|-----|---------|
| **Super key** | Any set of columns that uniquely identifies a row |
| **Candidate key** | A **minimal** super key (subset of super key) — can uniquely identify each row |
| **Primary key** | The **one** candidate key you chose (NOT NULL, unique) → gets clustered index |
| **Alternate key** | Other candidate keys → `UNIQUE` constraint |
| **Foreign key** | Column referencing another table's key (⚠️ not auto-indexed) |

```sql
CREATE TABLE Employee (
    EmpID INT PRIMARY KEY,        -- Candidate Key 1 (chosen as PK)
    Email VARCHAR(50) UNIQUE,     -- Candidate Key 2
    SSN   VARCHAR(15) UNIQUE      -- Candidate Key 3
);
```
> A table can have **many candidate keys, only one primary key**.

### Constraints (prevent duplicate/invalid data)
`PRIMARY KEY` · `UNIQUE` · `FOREIGN KEY` · `CHECK` · `NOT NULL` · `DEFAULT`

### FK delete behaviour
| Option | Effect |
|--------|--------|
| `ON DELETE CASCADE` | Parent deleted → **children deleted too** |
| `ON DELETE SET NULL` | Parent deleted → child FK set to **NULL** |

---

## 2️⃣ Relationship types

| Type | Meaning | Example |
|------|---------|---------|
| **One-to-One** | Each A has at most one B and vice-versa | Author writes only one book; book has one author |
| **One-to-Many** | One A → many B; each B → one A | Author writes many books; a book has one author |
| **Many-to-Many** | Many A ↔ many B (needs a **junction table**) | Authors ↔ Books |

---

## 3️⃣ Normalization — structure data to **eliminate redundancy**

> `1NF → 2NF → 3NF → BCNF` (higher = fewer redundancies, more joins)

### 🥇 1NF — Atomic values, no duplicate rows
- Each column holds **atomic (indivisible)** values.
- No multi-valued columns; each row unique.

### 🥈 2NF — No **partial** dependency
- Must be in 1NF **and** every non-key column depends on the **full** primary key (matters for composite keys).

```
Enrollment(StudentID, CourseID, CourseName)    ❌  CourseName depends only on CourseID
→ Split:
Student(StudentID, Name)
Course(CourseID, CourseName)
Enrollment(StudentID, CourseID)
```

### 🥉 3NF — No **transitive** dependency
- Must be in 2NF **and** non-key columns depend **only on the PK**, not on another non-key column.

```
Employee(EmployeeID, Name, ZipCode, City)      ❌  City depends on ZipCode, not on EmployeeID
→ Split:
Employee(EmployeeID, Name, ZipCode)
ZipCode(ZipCode, City)
```

| Normal form | Eliminates |
|-------------|-----------|
| 1NF | Duplicate rows, multi-valued columns |
| 2NF | Partial dependency |
| 3NF | Transitive dependency |

---

## 4️⃣ Denormalization — the opposite (on purpose)
Combine tables to **improve read performance** (fewer joins).

| | Normalized | Denormalized |
|---|-----------|--------------|
| Reads | Slower (joins) | ⚡ Faster |
| Writes | ⚡ Faster | Slower (duplicated data to update) |
| Redundancy | Low | High |
| Use for | OLTP, data integrity critical (banking) | Read-heavy: analytics, reporting |

---

## 🧠 Quick recall
- **PK = chosen candidate key.** FK not indexed by default.
- 2NF = "whole key", 3NF = "nothing but the key".
- Normalize for **integrity**, denormalize for **read speed**.

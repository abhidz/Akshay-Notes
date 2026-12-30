# 🧩 CTE vs Temp Tables

## 1️⃣ CTE — Common Table Expression

> A **temporary named result set** defined with `WITH`, valid **only for the single statement** that follows. More like a named subquery — **no physical storage**.

```sql
WITH ActiveDepartments AS (
    SELECT DepartmentID, DepartmentName FROM Department WHERE IsActive = 1
)
SELECT e.EmployeeID, e.Name, d.DepartmentName
FROM Employee e
JOIN ActiveDepartments d ON e.DepartmentID = d.DepartmentID;
```

### Reuse it multiple times in the same query
```sql
WITH ActiveDepartments AS (
    SELECT DepartmentID, DepartmentName FROM Department WHERE IsActive = 1
)
SELECT e.EmployeeID, e.Name, d.DepartmentName, DeptStats.EmployeeCount
FROM Employee e
JOIN ActiveDepartments d ON e.DepartmentID = d.DepartmentID
JOIN (
    SELECT e.DepartmentID, COUNT(e.EmployeeID) AS EmployeeCount
    FROM Employee e
    JOIN ActiveDepartments d ON e.DepartmentID = d.DepartmentID   -- CTE used again
    GROUP BY e.DepartmentID
) DeptStats ON e.DepartmentID = DeptStats.DepartmentID;
```

### ✅ Why use a CTE
- **Readable:** breaks complex queries into logical parts (vs. nested subqueries that are hard to debug).
- **Reusable** within the same query (a subquery can't be referenced multiple times).
- **Recursive:** supports hierarchical data (org charts, trees).
- Works with `SELECT / INSERT / UPDATE / DELETE`.
- Scope limited to the query → no clutter.

---

## 2️⃣ Temp Table

> A **real table** stored temporarily in **tempdb**. Data persists for the **session** (or until dropped).

```sql
CREATE TABLE #CategoryRevenue (category_id INT, total_revenue DECIMAL(18,2));

INSERT INTO #CategoryRevenue
SELECT category_id, SUM(sales_revenue) FROM sales GROUP BY category_id;

SELECT c.category_name, t.total_revenue
FROM categories c JOIN #CategoryRevenue t ON c.category_id = t.category_id;

DROP TABLE #CategoryRevenue;   -- optional: dropped automatically when session ends
```
Also: `SELECT ... INTO #Temp FROM ...`

| Kind | Symbol | Visible to |
|------|--------|-----------|
| **Local** temp table | `#Temp` | Only the session that created it (not other tabs) |
| **Global** temp table | `##Temp` | All sessions |
| **Table variable** | `@Temp` | Current batch; good for **small** datasets |

Can have **indexes, constraints**, store **large datasets**, be reused across many queries.

---

## ⚔️ CTE vs Temp Table

| | **CTE** | **Temp Table** |
|---|---------|----------------|
| Stored | ❌ Not physically | ✅ In **tempdb** |
| Lifetime | **One statement** | Session / until dropped |
| Reuse | Multiple times **in same query** | Across **many queries** |
| Indexes | ❌ | ✅ Can be indexed |
| Recursion | ✅ | ❌ |
| Best for | Readability, recursion, one-shot filtering | Large intermediate results reused several times |

> 🧠 **Use CTE when:** recursive query or temporary filtering in a single execution.
> **Use Temp Table when:** large data, need indexes, or reuse across multiple queries.

### Example scenario — "Total revenue per category, reuse later"
- **Without** either: repeat the same aggregate subquery in every query → duplicated logic, hard to read.
- **With temp table:** compute once, reuse many times ✅

---

## 🧠 Quick recall
- CTE = named subquery (`WITH`), one statement, readable, recursive.
- Temp table = real table in tempdb, indexable, session-wide.
- `#` = local, `##` = global.

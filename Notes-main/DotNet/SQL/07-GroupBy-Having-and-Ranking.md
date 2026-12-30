# 📊 WHERE vs HAVING, Aggregates & Ranking Functions

## 1️⃣ WHERE vs HAVING ⭐

| | **WHERE** | **HAVING** |
|---|-----------|-----------|
| Filters | **Individual rows** | **Groups** (after aggregation) |
| Runs | **Before** `GROUP BY` | **After** `GROUP BY` |
| Aggregates (`SUM`, `COUNT`) | ❌ Not allowed | ✅ Allowed |
| Needs `GROUP BY`? | No | Normally yes |
| Works with | `SELECT`, `UPDATE`, `DELETE` | `SELECT` only |
| Typical functions | Single-row (`UPPER`, `LOWER`) | Multi-row (`SUM`, `COUNT`) |

```sql
SELECT Department, COUNT(*) AS EmployeeCount
FROM Employee
WHERE Salary > 50000          -- 1. filter rows first
GROUP BY Department           -- 2. group
HAVING COUNT(*) > 5;          -- 3. filter groups
```

> `HAVING` was added to SQL because `WHERE` cannot be used with aggregate functions.

### Logical processing order
```
FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY
```

## 2️⃣ Rules for aggregates in SELECT
Every column in `SELECT` must be either:
1. **Aggregated** (`COUNT()`, `SUM()`…), **or**
2. In the **`GROUP BY`**.

```sql
-- ❌ EmpName is neither aggregated nor grouped → error
SELECT DeptName, EmpName, COUNT(EmpID) FROM ... GROUP BY DeptName;

-- ✅
SELECT d.DeptName, COUNT(e.EmpID) AS EmployeeCount
FROM Employees e INNER JOIN Departments d ON e.DeptID = d.DeptID
WHERE e.IsActive = 1                   -- filter rows first
GROUP BY d.DeptName
HAVING COUNT(e.EmpID) > 5              -- filter after aggregation
ORDER BY EmployeeCount DESC;           -- can order by aggregate
```

---

## 3️⃣ Ranking window functions 🏅

Given Amounts `500, 500, 400, 300`:

| Function | Result | Behaviour |
|----------|--------|-----------|
| `ROW_NUMBER()` | 1, 2, 3, 4 | **Unique** sequence, no ties |
| `RANK()` | 1, 1, 3, 4 | Ties share rank, **gaps** after |
| `DENSE_RANK()` | 1, 1, 2, 3 | Ties share rank, **no gaps** |

```sql
SELECT SalesPerson, Dept, Amount,
    ROW_NUMBER() OVER (ORDER BY Amount DESC)                      AS RowNo,
    ROW_NUMBER() OVER (PARTITION BY Dept ORDER BY Amount DESC)    AS RowNoPerDept,
    RANK()       OVER (ORDER BY Amount DESC)                      AS RankNo,
    DENSE_RANK() OVER (PARTITION BY Dept ORDER BY Amount DESC)    AS DenseRankPerDept
FROM Sales;
```

- **`PARTITION BY`** = restart ranking per group (like GROUP BY but keeps rows).
- **Salary banding** → `DENSE_RANK` (same salary = same band, next band is +1).
- Competition-style ranking → `RANK`.

### ⚠️ Why can't I filter a window function in WHERE?
SQL evaluates **WHERE before window functions**, so the rank column **doesn't exist yet** → *"Invalid column name"*.
**Fix:** wrap in a CTE/subquery, then filter in the outer query:
```sql
WITH Ranked AS (
    SELECT *, DENSE_RANK() OVER (PARTITION BY CategoryId ORDER BY Price DESC) AS rnk
    FROM Products
)
SELECT * FROM Ranked WHERE rnk <= 3;
```

---

## 🧠 Quick recall
- WHERE = rows, HAVING = groups.
- Non-aggregated SELECT columns → GROUP BY.
- ROW_NUMBER unique · RANK gaps · DENSE_RANK no gaps.
- Filter on a window function → needs CTE/subquery.

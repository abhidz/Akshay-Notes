# 🧪 SQL Interview Query Practice

> Handy patterns from my practice DB (`Employees`, `Departments`, `Sales`, `Customers`, `Orders`, `Products`).

---

## 1️⃣ Find duplicates
```sql
SELECT c.CustomerName, c.Status, COUNT(*) AS DuplicateCount
FROM Customers c
GROUP BY c.CustomerName, c.Status
HAVING COUNT(*) > 1;
```

## 2️⃣ Delete duplicates (keep one)
```sql
WITH CTE AS (
    SELECT *, ROW_NUMBER() OVER (PARTITION BY CustomerName, Status ORDER BY CustomerId) AS rn
    FROM Customers
)
DELETE FROM CTE WHERE rn > 1;
```

## 3️⃣ Nth highest salary (e.g. 6th)
```sql
DECLARE @N INT = 6;
SELECT DISTINCT Salary FROM Employee
ORDER BY Salary DESC
OFFSET (@N - 1) ROWS FETCH NEXT 1 ROW ONLY;
```
Or with `DENSE_RANK() OVER (ORDER BY Salary DESC)` and filter rank = N in an outer query.
**Second highest sale:** `DENSE_RANK() = 2`.

## 4️⃣ Top 3 products per category
```sql
WITH Ranked AS (
    SELECT CategoryId, ProductId, ProductName, Price,
           DENSE_RANK() OVER (PARTITION BY CategoryId ORDER BY Price DESC) AS Rnk
    FROM Products
)
SELECT * FROM Ranked WHERE Rnk <= 3 ORDER BY CategoryId, Rnk;
```
**Top 3 by sales per category:** aggregate `SUM(Quantity)` first (in a CTE or `#Temp` table), then `DENSE_RANK() PARTITION BY CategoryId ORDER BY TotalSold DESC`.
> A temp table helps readability/perf when you need several steps before the final result.

## 5️⃣ Total sales per customer
```sql
SELECT c.CustomerId, c.CustomerName, SUM(o.Quantity * p.Price) AS TotalSales
FROM Orders o
JOIN Customers c ON o.CustomerId = c.CustomerId
JOIN Products  p ON o.ProductId  = p.ProductId
GROUP BY c.CustomerId, c.CustomerName
ORDER BY TotalSales DESC;
```

## 6️⃣ Customers who bought from more than one category
```sql
... JOIN Products p ON o.ProductId = p.ProductId
GROUP BY c.CustomerId, c.CustomerName
HAVING COUNT(DISTINCT p.CategoryId) > 1;
```

## 7️⃣ Employees reporting to the same manager (self join)
```sql
SELECT E1.EmployeeName AS Employee, E1.ManagerId, E2.EmployeeName AS Manager
FROM Employees E1
JOIN Employees E2 ON E1.ManagerId = E2.EmployeeId
ORDER BY E1.ManagerId, E1.EmployeeName;
```

## 8️⃣ Customers with no orders in the last year → mark inactive
```sql
UPDATE Customers SET IsActive = 0
WHERE CustomerId NOT IN (
    SELECT DISTINCT CustomerId FROM Orders WHERE OrderDate >= DATEADD(YEAR, -1, GETDATE())
);
```
> ⚠️ `NOT IN` breaks if the subquery returns NULL → prefer `NOT EXISTS`.

---

## 9️⃣ JOIN warm-ups (Employees ⟷ Departments)

| Task | Key idea |
|------|----------|
| All employees incl. those **without** a dept | `Employees e LEFT JOIN Departments d` |
| All departments incl. those **without** employees | `Departments d LEFT JOIN Employees e` |
| Departments with **no** employees | `LEFT JOIN … WHERE e.DeptID IS NULL` |
| Employees with **no** department | `WHERE e.DeptID IS NULL` |
| Only matching rows | `INNER JOIN` |
| Employees in IT & Finance | `WHERE d.DeptName IN ('IT','Finance')` |
| Total salary per dept / location | `GROUP BY d.DeptName` / `d.Location` + `SUM` |
| Departments with > 1 employee | `GROUP BY … HAVING COUNT(e.EmpID) > 1` |
| Highest salary per dept + who | `ROW_NUMBER() OVER (PARTITION BY d.DeptID ORDER BY e.Salary DESC)` = 1 |
| Avg salary only for depts that have employees | `INNER JOIN` + `AVG` |

## 🔟 Sales table
- Total / average sales per department → `GROUP BY Dept` + `SUM/AVG`
- SalesPersons with more than 1 sale → `GROUP BY SalesPerson HAVING COUNT(*) > 1`
- Top 2 highest in Electronics → `SELECT DISTINCT TOP 2 Amount … WHERE Dept = 'Electronics' ORDER BY Amount DESC`

---

## 🧠 Patterns to remember
| Need | Tool |
|------|------|
| Top-N per group | `DENSE_RANK/ROW_NUMBER` + `PARTITION BY` in CTE |
| Duplicates | `GROUP BY … HAVING COUNT(*) > 1` / `ROW_NUMBER` |
| Missing relationship | `LEFT JOIN … IS NULL` or `NOT EXISTS` |
| Filter after aggregate | `HAVING` |
| Hierarchy | recursive CTE / self-join |

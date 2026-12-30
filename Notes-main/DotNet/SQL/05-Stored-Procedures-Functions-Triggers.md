# ⚙️ Stored Procedures, Functions, Triggers & Misc

## 1️⃣ Stored Procedure vs Function ⭐ (classic interview Q)

| | **Stored Procedure (SP)** | **Function (UDF)** |
|---|---------------------------|--------------------|
| Return | **Optional**; 0 or many values (OUT params, result sets). `RETURN` mostly for status codes | **Must** return a value (scalar or table) — `RETURNS` |
| Called with | `EXEC ProcName` | Inside a query: `SELECT dbo.Fn(...)` or `FROM dbo.Fn(...)` |
| Use in `SELECT` | ❌ No | ✅ Yes |
| DML (INSERT/UPDATE/DELETE) | ✅ Allowed | ❌ **Only SELECT** |
| Transactions | ✅ Yes (`BEGIN TRAN…`) | ❌ No |
| `TRY…CATCH` | ✅ Yes | ❌ No |
| Parameters | Input **and Output** | **Input only** |
| Call each other | SP **can call** functions | Function **cannot call** SP |
| Best for | Business logic, complex operations, batch processing, transactions | Reusable calculations inside queries |

### Stored Procedure
```sql
CREATE PROCEDURE GetEmployeeDetails @EmpId INT
AS
BEGIN
    SET NOCOUNT ON;
    SELECT EmpId, Name, Salary FROM Employee WHERE EmpId = @EmpId;
END;

EXEC GetEmployeeDetails @EmpId = 101;
```
Benefits: less network traffic (send name + args only), execution plan reuse, security.

### Scalar function
```sql
CREATE FUNCTION GetEmployeeSalary (@EmpId INT) RETURNS INT
AS
BEGIN
    DECLARE @Salary INT;
    SELECT @Salary = Salary FROM Employee WHERE EmpId = @EmpId;
    RETURN @Salary;
END;

SELECT dbo.GetEmployeeSalary(101) AS Salary;
```

### Table-valued function (acts like a parameterized view)
```sql
CREATE FUNCTION GetHighSalaryEmployees(@MinSalary INT)
RETURNS TABLE AS
RETURN (SELECT EmpId, Name, Salary FROM Employee WHERE Salary > @MinSalary);

SELECT * FROM dbo.GetHighSalaryEmployees(50000);   -- used like a table in FROM
```

> ⚠️ **Performance:** a scalar function in `WHERE` runs **row by row** → slow. Prefer inline TVFs / joins.

---

## 2️⃣ Triggers ⚡
A special stored procedure that **fires automatically** on events.

| Type | When | Example |
|------|------|---------|
| **AFTER** (post) | After INSERT/UPDATE/DELETE completes | Audit log |
| **INSTEAD OF** | **Replaces** the operation | Soft delete, custom validation |
| **DDL trigger** | On schema changes (`CREATE/DROP TABLE`) | Block drops |

```sql
CREATE TRIGGER trg_AfterInsert ON Employee AFTER INSERT AS
BEGIN PRINT 'New employee added!'; END;

CREATE TRIGGER trg_InsteadOfDelete ON Employee INSTEAD OF DELETE AS
BEGIN PRINT 'Deletion not allowed!'; END;

CREATE TRIGGER trg_PreventDropTable ON DATABASE FOR DROP_TABLE AS
BEGIN PRINT 'Table drop prevented!'; ROLLBACK; END;
```
**Use for:** auditing, soft deletes (move to archive), cascading updates, enforcing rules.
⚠️ **Overhead** — avoid complex logic. Prefer constraints & stored procedures when possible.

---

## 3️⃣ Table-Valued Parameter (TVP)
Pass a **table/list** from C# to a stored procedure.

```sql
CREATE TYPE udEmpTable AS TABLE (Id INT, Name VARCHAR(250));   -- Programmability → Types → User-Defined Table Types

CREATE PROCEDURE InsertEmployee @emp udEmpTable READONLY       -- must be READONLY (no DML on the TVP)
AS INSERT INTO tblEmp SELECT * FROM @emp;
```
```csharp
var dt = new DataTable();                       // build from List<T> / DataTable
var p = cmd.Parameters.AddWithValue("@emp", dt);
p.SqlDbType = SqlDbType.Structured;
p.TypeName  = "dbo.udEmpTable";
```

---

## 4️⃣ DELETE vs TRUNCATE vs DROP

| | **DELETE** | **TRUNCATE** | **DROP** |
|---|-----------|--------------|----------|
| Type | **DML** | **DDL** | **DDL** |
| Removes | Rows (with `WHERE`) | **All rows** | **Whole object** (table, view, index…) + rows, indexes, privileges |
| `WHERE` | ✅ | ❌ | ❌ |
| Rollback | ✅ | ✅ inside an explicit transaction | ✅ inside an explicit transaction |
| Triggers | Fires | Doesn't fire | — |
| Identity | Not reset | **Reset** | Gone |
| Speed | Slower (row-by-row logging) | ⚡ Fast | — |

---

## 5️⃣ NULL-handling functions (SQL Server)

| Function | Does |
|----------|------|
| `ISNULL(a, b)` | Returns `b` if `a` is NULL |
| `COALESCE(a, b, c…)` | First **non-NULL** value (ANSI standard) |
| `NULLIF(a, b)` | Returns **NULL if a = b**, else `a` |

> `NVL` / `NVL2` are **Oracle** functions → in SQL Server use `ISNULL` / `COALESCE` / `CASE`.

---

## 🧠 Quick recall
- **SP** = can modify, transact, output params. **Function** = must return, SELECT only, usable in queries.
- **Trigger** = auto-fire; AFTER vs INSTEAD OF vs DDL.
- **TVP** = pass list to SP, READONLY.

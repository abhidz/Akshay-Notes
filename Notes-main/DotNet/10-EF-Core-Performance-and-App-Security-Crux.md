# EF Core Performance and Application Security: Crux

> Source: `CSharp.one` (pages "Performance & Query Optimization" and "Application Security — CRUX", 8 Oct 2025). See also [EFCore/08-Performance-Optimization](../EFCore/08-Performance-Optimization.md).

## Performance and query optimisation

### Loading strategies
- **Eager loading**: `Include()` when you know related data is required.
- **Lazy loading**: enable by marking navigation properties `virtual`. Issue: triggers an extra SQL call per child property access, so use carefully.

### Query optimisation techniques
- **AsNoTracking()**: faster for read-only data, EF won't track entities.
- **Select()** only the columns you need, avoiding loading unnecessary data.
- **Limit results**, e.g. `.Take(100)`, to prevent large unnecessary result sets.
- **AsSplitQuery()**: prevents Cartesian explosion when including multiple related entities.
- Use **FromSqlInterpolated()** instead of `FromSqlRaw()` to prevent SQL injection.
- Don't directly concatenate user input into SQL; always use parameterized or interpolated queries.
- Check the **query execution plan**: Index Seek or Table Scan helps spot bottlenecks.

### SQL and indexing best practices
- **Avoid functions on indexed columns**:
  ```sql
  WHERE LOWER(Name) = 'john'   -- ❌ avoid (index not used)
  WHERE Name = 'John'          -- ✅ uses index
  ```
- **Index** frequently used columns, foreign keys and join columns.
- **Prefer efficient joins**:
  - Use `INNER JOIN` whenever possible.
  - Use `LEFT JOIN` cautiously, with selective filtering.
  - Avoid `FULL OUTER JOIN` and `CROSS JOIN` on large datasets.

### SQL window functions (advanced optimisation)
Use `ROW_NUMBER()` for ranking and pagination:

```sql
ROW_NUMBER() OVER (ORDER BY Amount DESC) AS RowNo,
ROW_NUMBER() OVER (PARTITION BY Dept ORDER BY Amount DESC) AS RowNoPartition
```

### Quick summary (memory hook)
AsSplitQuery | AsNoTracking | Selective Columns | Indexed Joins | No Functions on Indexed Fields | FromSqlInterpolated for Security | Check Execution Plan

---

## Application security: CRUX

**Authentication and authorization**
- Use secure authentication frameworks (ASP.NET Identity, OAuth, JWT).
- Role-based / policy-based authorization: protect controllers, APIs and views with `[Authorize]`.
- Strong password policy: length, complexity, hashing (BCrypt, PBKDF2).

**Input and data protection**
- Validate all input server-side; never trust client-side validation alone.
- Parameterized queries / ORM protection against SQL injection; use `FromSqlInterpolated()` in EF Core instead of string concatenation.
- Sanitize output (encode dynamic HTML) to prevent XSS.

**Data transmission and storage**
- Always use HTTPS (TLS) to encrypt data in transit.
- Encrypt sensitive data at rest: AES or built-in data protection APIs.
- Never store credentials or secrets in code: Azure Key Vault, AWS Secrets Manager or environment variables.

**Session and cookie security**
- `Secure` and `HttpOnly` cookie flags to prevent theft via client-side scripts.
- Anti-forgery tokens (`[ValidateAntiForgeryToken]`) against CSRF.
- Proper session timeout and re-authentication.
- Avoid exposing session IDs in URLs.

**API and request security**
- Configure CORS correctly: allow only trusted domains.
- Rate-limit APIs against brute-force and DoS attacks.

**Error handling and logging**
- Don't expose stack traces or internal errors to users.
- Log security events: failed logins, access violations.
- Use centralized logging (e.g. Serilog + Application Insights).

**Regular maintenance**
- Keep frameworks, NuGet packages and servers updated.
- Perform periodic vulnerability scans and penetration tests.
- Implement monitoring and alerting for anomalies.

# 1. Broken Access Control (IDOR)

The #1 OWASP risk. A logged-in user can access something that is not theirs.

`[Authorize]` only proves the user is logged in. It does not prove the data is theirs.

## Example: Case Management

```csharp
// BAD: any logged-in user can read ANY case by guessing the id
[HttpGet("cases/{id}")]
public async Task<IActionResult> Get(int id)
{
    var c = await _db.Cases.FindAsync(id);
    return Ok(c);
}
```

User A calls `/cases/5` (their own), then tries `/cases/6` (User B's). Login worked, the ownership check is missing.

```csharp
// GOOD: filter by the current user in the query itself
[HttpGet("cases/{id}")]
public async Task<IActionResult> Get(int id)
{
    var userId = User.GetUserId();
    var c = await _db.Cases
        .FirstOrDefaultAsync(x => x.Id == id && x.OwnerId == userId);
    return c is null ? NotFound() : Ok(c);
}
```

## Key points

- Put the ownership or tenant check in the query. An EF Core global query filter can do it for every query.
- Return 404, not 403, so attackers cannot tell whether the id exists.
- GUIDs make guessing harder but are not a fix. The check is the fix.

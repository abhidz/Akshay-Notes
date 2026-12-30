# 🕸️ Relationships & Working with Related Data

## 1️⃣ Relationship types

| Type | Example |
|------|---------|
| **One-to-One** | `User` ↔ `UserProfile` |
| **One-to-Many** | One `Category` → many `Product` |
| **Many-to-Many** | Many `Student` ↔ many `Course` |

```csharp
// 1:1
public class User        { public int Id { get; set; } public UserProfile UserProfile { get; set; } }
public class UserProfile { public int Id { get; set; } public int UserId { get; set; } public User User { get; set; } }

// 1:M  (make collection virtual to support lazy loading)
public class Category { public int Id { get; set; } public ICollection<Product> Products { get; set; } }
public class Product  { public int Id { get; set; } public int CategoryId { get; set; } public Category Category { get; set; } }

// Fluent API
modelBuilder.Entity<Order>()
    .HasOne(o => o.Customer)
    .WithMany(c => c.Orders)
    .HasForeignKey(o => o.CustomerId);
```

### Shadow foreign key
If you define only the **navigation** (`public Customer Customer {get;set;}`) and no FK property, EF creates `CustomerId` as a **shadow property** (exists in DB & change tracker, **not** in your class).

---

## 2️⃣ Many-to-Many (EF Core 5/6+) ⭐

**Skip navigations** — just add a `List<Other>` on both sides; EF creates the **join table** (3 tables) automatically.

```csharp
public class Cover  { public int CoverId  { get; set; } public List<Artist> Artists { get; set; } }
public class Artist { public int ArtistId { get; set; } public List<Cover>  Covers  { get; set; } }
// → tables: Artists, Covers, ArtistCover (composite key: ArtistsArtistId + CoversCoverId)
```
- The composite key enforces **unique entry per row**.
- Skip navigations need **objects** (no explicit Id like in 1:M).
- **Skip with payload** (extra columns in join) → use an **explicit join class** (`CourseStudent`) — allows DB-generated data in extra columns.

### Common M:M operations
| Scenario | Approach |
|----------|----------|
| **New cover + new artist** | `newArtist.Covers.Add(newCover); _context.Artists.Add(newArtist);` |
| **Existing cover + existing artist** | `cover.Artists.Add(artist)` (both tracked) → `SaveChanges` |
| **New cover + existing artist** | Find artist, `cover.Artists.Add(artist)`, `Covers.Add(cover)` |
| **Unassign** | `cover.Artists.RemoveAt(0)` |
| **Reassign** | Remove from one, add to another |
| **Delete an object in a relationship** | Remove entity; join rows removed automatically |

---

## 3️⃣ One-to-One notes
- A book has **one cover** — enforce uniqueness of FK to prevent two books sharing one cover.
- Replace a cover: `book.Cover = new Cover {...}` → old one orphaned/replaced (watch unique FK).

---

## 4️⃣ Inserting parent + child ⚠️

| Case | What EF does |
|------|--------------|
| **New parent + new children** | `context.Authors.Add(author)` → graph all marked **Added** → one `SaveChanges` |
| **Add new child to tracked parent** | `author.Books.Add(new Book{...})` → child's FK **auto-set**; state = **Added** (key not set) |
| **Child with FK only** | `new Book { AuthorId = 5 }` → `Books.Add(book)` (no DB call to find author) |
| **Add child via child.Author = existing** | Use tracked parent in reference property |

> ⚠️ **Beware accidental inserts:** passing a **pre-existing entity** into `DbSet.Add()` tries to **INSERT** it (key already set → **PK duplicate error**). Use `Update`/tracked entity instead.

---

## 5️⃣ Deleting related data

- `context.Authors.Remove(author)` → marks **Deleted**; **change tracker also marks tracked dependents (books) Deleted**.
- **EF Core enforces cascade deletes** for tracked dependents; **database also enforces** cascade delete for the rest → *"Database's cascade delete takes care of books when author is deleted."*
- **Dependents that can't be orphaned** → cascade delete (required FK).
- Removing from in-memory collection: `author.Books.Remove(book)` → book deleted/orphaned depending on config.

```csharp
void DeleteAnAuthor()
{
    var author = context.Authors.Find(3);
    context.Authors.Remove(author);      // marks Deleted (+ tracked children)
    context.SaveChanges();               // DELETE book(s) then DELETE author
}
```

---

## 6️⃣ Projections & tracking
- **Anonymous types are NOT tracked.**
- But **entities inside** an anonymous type (e.g. `Books = a.Books`) **are tracked**.
- `Select()` into DTOs = best for read-only API responses.

---

## 7️⃣ Updating related data

| Context | Behaviour |
|---------|-----------|
| **Same (tracked) DbContext** | Modify `author.Books[0].BasePrice = 10;` → only that column updated |
| **New DbContext (disconnected)** | No history → `Update()`/`State = Modified` → **all properties** updated |

```csharp
newContext.Entry(author.Books[0]).State = EntityState.Modified;
```

---

## 🧠 Quick recall
- M:M = two `List<>` navigations → EF builds join table.
- Payload in join → explicit join entity.
- `Add()` on an existing entity ⇒ duplicate key error.
- Removing parent cascades (EF + DB).

# ✅ Validation in ASP.NET Core APIs

> **Best practice:** validate **early — before hitting the database** — and return **400** with a body that lists **error messages per property**.

## 1️⃣ Automatic model validation — `[ApiController]`
- Automatically validates `ModelState` for `[FromBody]` parameters.
- **Returns `400 Bad Request` automatically** for invalid models (with `ProblemDetails`/`ValidationProblemDetails`).
- ✅ No need to check `ModelState.IsValid` manually.
- `ModelState` = **dictionary containing the state of the model + model-binding validation**; holds a **collection of error messages for each property**.
- Annotations are checked during **model binding** and affect the ModelState dictionary.

> 📌 Put validation on **DTOs**, not Domain classes. Data annotations on domain classes are only triggered based on the **DB provider** (e.g. SQLite doesn't trigger on `SaveChanges`, SQL Server throws exception) — too late and inconsistent.

---

## 2️⃣ Three ways to validate

### A) Built-in Data Annotations
`[Required]`, `[Range]`, `[StringLength]`, `[EmailAddress]`, `[RegularExpression]` — validate a **single property**.

```csharp
public class ProductDto
{
    [Required]                public string Name { get; set; }
    [Range(1, 1000)]          public int Quantity { get; set; }
    [StringLength(50)]        public string Category { get; set; }
}
```

### B) Custom `ValidationAttribute`
```csharp
public class PositiveNumberAttribute : ValidationAttribute
{
    protected override ValidationResult IsValid(object value, ValidationContext ctx)
    {
        if (value == null || !(value is int intValue))
            return new ValidationResult(ErrorMessageString ?? "Value must be a positive integer");

        if (intValue <= 0)
            return new ValidationResult(ErrorMessageString ?? "Value must be positive");

        return ValidationResult.Success;
    }
}
// usage:  [PositiveNumber] public int Quantity { get; set; }
```
Use when you need a reusable single-property rule or need to **access other objects/data sources** via `ValidationContext`.

### C) `IValidatableObject` — **cross-property** validation
Validates an **entire object** — relationships between properties. DTO implements one method `Validate()`.

```csharp
public class EmployeeDto : IValidatableObject
{
    public string FirstName { get; set; }
    public string LastName  { get; set; }

    public IEnumerable<ValidationResult> Validate(ValidationContext validationContext)
    {
        if (FirstName == LastName)
            yield return new ValidationResult("FirstName and LastName can't be the same", new[] { "Course" });
    }
}
```
> ⚠️ **`Validate()` only runs if attribute validation passes.** If `FirstName` is empty (fails `[Required]`), .NET **stops** and won't call `Validate()`. So use it for *cross-validation*, not basic rules.

---

## 3️⃣ FluentValidation (third-party) 🔥
Fluent API for building validation rules — keeps validation out of DTOs, supports complex rules and DI.

```csharp
public class ProductValidator : AbstractValidator<Product>
{
    public ProductValidator()
    {
        RuleFor(p => p.Name).NotEmpty().WithMessage("Name is required");
        RuleFor(p => p.Price).GreaterThan(0).WithMessage("Price must be greater than 0");
    }
}
```

---

## 4️⃣ Comparison

| Approach | Scope | Good for |
|----------|-------|----------|
| Data annotations | **Single property** | Required, range, length |
| Custom attribute | Single property (reusable) | Business-specific rules |
| `IValidatableObject` | **Whole object / cross-property** | Property relationships |
| FluentValidation | Whole object, expressive | Complex, DI-aware rules |

**Validation error response** should contain the **validation message** in the body.

---

## 🧠 Quick recall
- `[ApiController]` → auto 400, no `ModelState.IsValid` check.
- Annotate **DTOs**, not domain entities.
- `IValidatableObject` runs only after property validation passes.
- PATCH → validate in service layer.

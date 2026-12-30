# IComparable & IComparer, Sorting

> Source: CSharp.one (pages: IComparable & IComparer, IComparable, IComparer 1.0, IComparer 2.0)

## IComparable and IComparer: the difference

| | IComparable | IComparer |
|---|---|---|
| Idea | Allows an object to compare itself with another object of the same type | A separate class compares two objects |
| Method | `int CompareTo(object obj);` (obj is the next element) | `int Compare(object x, object y);` |
| Implemented by | The class whose instances need to be compared | A separate comparer class |
| Use when | Default/natural sort order | You want multiple ways of comparing; you don't control the class (e.g. a dll); you want to avoid modifying the class with comparison logic; comparing two objects of different types |

- Used when sorting, comparing, or ordering objects.
- It compares the current object with the next object in line.
- Sorting in collections (Array, ArrayList, `List<T>`) uses the **strategy pattern**: under the hood a QuickSort algorithm remains the same, but by passing an `IComparer` (or using `IComparable`) you change the comparison logic dynamically (e.g. sorting strings case-sensitively or not).
- Doing the same with LINQ is easy too, but the above is more testable for complex cases.

**Return values**

| Value | Meaning |
|---|---|
| `0` | both equal (retain) |
| `+ve` | current > other (swap), e.g. `1` |
| `-ve` | current < other, e.g. `-1` |

---

## IComparable

Sorting a list with `Sort()` automatically uses `IComparable`.

```csharp
public class Person : IComparable
{
    public int Age { get; set; }

    public int CompareTo(object obj)
    {
        Person otherPerson = obj as Person;
        if (otherPerson != null)
            return this.Age.CompareTo(otherPerson.Age);
        else
            throw new ArgumentException("Object is not a Person");
    }
}

var employees = new List<Person> { /* ... */ };
employees.Sort(); // Automatically sorts using IComparable
```

Internal int structure implementation:

```csharp
public int CompareTo(int other)
{
    if (this < other) return -1;
    if (this > other) return 1;
    return 0;
}
```

### Example: SmartPhone sorted by price

```csharp
#region IComparable
public class SmartPhone : IComparable
{
    public string Name { get; set; }
    public int Price { get; set; }

    public int CompareTo(object obj)
    {
        // obj is the next object which is coming as a parameter
        if (obj == null) return 1;
        SmartPhone nextSmartPhone = obj as SmartPhone;
        return this.Price.CompareTo(nextSmartPhone.Price);
    }

    public override string ToString() => "Name: " + Name + "||" + " Price: " + Price;
}

static List<SmartPhone> GetSmartPhone()
{
    return new List<SmartPhone>()
    {
        new SmartPhone() { Name = "Samsung S20 Ultra", Price = 300 },
        new SmartPhone() { Name = "Samsung Note 10",   Price = 224 },
        new SmartPhone() { Name = "One Plus 8",        Price = 115 },
        new SmartPhone() { Name = "IPhone 11",         Price = 224 }
    };
}

// Use
var smartPhones = GetSmartPhone();
smartPhones.Sort();
foreach (var item in smartPhones)
{
    System.Console.WriteLine(item.ToString());
}
#endregion
```

- Only one method: `int CompareTo(object obj)`.
- Comparing: current > next → `1` [swap]; same → `0` [retain].
- E.g. to sort a list of integers, the sort method compares elements pairwise.

---

## IComparer 1.0

Used when sorting a class on which you don't have control (dll), or when you want multiple sorting criteria.

### Example: Display sorted by price

```csharp
#region IComparer
public class Display
{
    public double Price { get; set; }
    public string Resolution { get; set; }
    public string Size { get; set; }

    public static List<Display> GetDisplays()
    {
        return new List<Display>()
        {
            new Display() { Price = 300, Resolution = "564 * 900", Size = "..." },
            new Display() { Price = 115, /* ... */ },
            new Display() { Price = 224, /* ... */ }
        };
    }
}

public class SortDisplay : IComparer<Display>
{
    public int Compare(Display x, Display y)
    {
        Display firstDisplay = x as Display;
        Display secondDisplay = y as Display;
        return firstDisplay.Price.CompareTo(secondDisplay.Price);
    }
}

public class Use
{
    public static void Main()
    {
        var lstDisplays = GetDisplays();
        SortDisplay sorted = new SortDisplay();
        lstDisplays.Sort(sorted);
        foreach (var item in lstDisplays)
        {
            System.Console.WriteLine("RRPrice: " + item.Price + " Resolution: " + item.Resolution + " Size: " + item.Size);
        }
    }
}
#endregion
```

### Example: Product sorted by price or rating (multiple comparers)

```csharp
public class Product
{
    public decimal Price { get; set; }
    public double Rating { get; set; }
}

public class ProductPriceComparer : IComparer
{
    public int Compare(object x, object y)
    {
        Product productX = x as Product;
        Product productY = y as Product;

        if (productX == null || productY == null)
            throw new ArgumentException("Both arguments must be of type Product");

        // Compare by price
        return productX.Price.CompareTo(productY.Price);
    }
}

public class ProductRatingComparer : IComparer
{
    public int Compare(object x, object y)
    {
        Product productX = x as Product;
        Product productY = y as Product;

        if (productX == null || productY == null)
            throw new ArgumentException("Both arguments must be of type Product");

        // Compare by rating
        return productX.Rating.CompareTo(productY.Rating);
    }
}

IComparer priceComparer = new ProductPriceComparer();
IComparer ratingComparer = new ProductRatingComparer();

// Sort by price
products.Sort(priceComparer);
// Sort by rating
products.Sort(ratingComparer);
```

---

## Ways to sort in C#

```csharp
// Way 1: List<T>.Sort with a comparer (sorts the existing list, no new allocation)
var list = arr.ToList();
list.Sort(new EmployeeNameComparer());

// Way 2: Array.Sort with a comparer
Array.Sort(arr, new EmployeeNameComparer());

// Using lambda
employees.Sort((x, y) => x.Salary.CompareTo(y.Salary));
list.Sort((x, y) => x.Price.CompareTo(y.Price)); // O(n log n), no copy

// LINQ OrderBy: creates a new sorted list
list = list.OrderBy(p => p.Price).ToList(); // O(n log n) + memory allocation
```

- `Sort()` sorts the existing list, no new allocation, so it is slightly better for performance-critical scenarios.
- `OrderBy(...).ToList()` creates a new sorted list.

---

## IComparer 2.0: sorting mixed data

**Real use case:** sorting mixed data in a UI grid (e.g. Excel-like applications).

```csharp
public class MixedDataComparer : IComparer<object>
{
    public int Compare(object x, object y)
    {
        if (x == null || y == null)
            return 0; // Treat nulls as equal

        if (x is int intX && y is int intY)
            return intX.CompareTo(intY);

        if (x is DateTime dtX && y is DateTime dtY)
            return dtX.CompareTo(dtY);

        if (x is string strX && y is string strY)
            return strX.CompareTo(strY);

        // Handle string-to-number comparison
        if (x is string strNumX && int.TryParse(strNumX, out int parsedX))
            return parsedX.CompareTo(y);

        if (y is string strNumY && int.TryParse(strNumY, out int parsedY))
            return x.CompareTo(parsedY);

        // Default to string comparison
        return x.ToString().CompareTo(y.ToString());
    }
}

// Use case
var list = new List<object> { 10, "5", DateTime.Now, "hello", 3, "2023-01-01" };
list.Sort(new MixedDataComparer());
```

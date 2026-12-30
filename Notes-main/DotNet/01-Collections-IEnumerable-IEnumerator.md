# Collections: IEnumerable, IEnumerator, IList, IQueryable

> Source: CSharp.one (pages: IEnumerable → ICollection → IList, Why .NET needs both, IEnumerable<T>, IEnumerable & IEnumerator Code, IEnumerable Vs List 1.1 / 1.2, IQueryable, .AsQueryable())

## IEnumerable<T> → ICollection<T> → IList<T>

| Interface | Provides |
|---|---|
| `IEnumerable<T>` | enumeration only |
| `ICollection<T>` | enumeration + modification |
| `IList<T>` | enumeration + modification + index access |

```csharp
interface IEnumerable<T>
interface ICollection<T> : IEnumerable<T>
interface IList<T> : ICollection<T>
interface IList<T> : ICollection<T>, IEnumerable<T>, IEnumerable
interface IList : ICollection, IEnumerable
class List<T> : IList<T>, IList, IReadOnlyList<T>
interface IReadOnlyList<out T> : IEnumerable<T>, IEnumerable, IReadOnlyCollection<T>
```

**IEnumerable<T>**
- The base interface for most collections in .NET.
- Defines a contract for types that can be enumerated (iterated) over.
- Provides a read-only, forward-only cursor to traverse a collection.
- Lazy loading: can be used for deferred execution (e.g. IEnumerable from database queries).
- No order guarantee as there is no index.

**ICollection<T>**
- Extends `IEnumerable<T>` and adds methods for modifying the collection.
- Methods: `Add()` / `Remove()` / `Count()` / `Clear()` / `Contains()`.

**IList<T>**
- Extends `ICollection<T>`.
- Adds functionality specifically for index-based access.
- Provides more flexibility than `IEnumerable<T>`.
- Methods: `Item[]` / `Insert()` (add at specified index) / `RemoveAt()` / `IndexOf` / `Remove`.
- Note: LinkedList can't be accessed by index.

### Full hierarchy

```
IEnumerable<T>   (root interface)
├─ ICollection<T> → IList<T> / ISet<T>  → mutable, general-purpose collections
│   └─ IReadOnlySet<T> (from .NET 6+)
├─ IReadOnlyCollection<T> → IReadOnlyList<T> / IReadOnlySet<T> → immutable/read-only collections
│   └─ IReadOnlyDictionary<TKey, TValue> : IEnumerable<KeyValuePair<TKey, TValue>>
├─ IDictionary<TKey, TValue> : IEnumerable<KeyValuePair<TKey, TValue>>
├─ IGrouping<TKey, TElement> : IEnumerable<TElement>
├─ ILookup<TKey, TElement> : IEnumerable<IGrouping<TKey, TElement>>
└─ IQueryable<T> : IEnumerable<T>
```

- `IDictionary<TKey,TValue>` / `IReadOnlyDictionary<TKey,TValue>` → key/value collections.
- `IGrouping<TKey,TElement>` / `ILookup<TKey,TElement>` → used in LINQ group operations.
- `IQueryable<T>` → parallel branch, adds expression tree support for deferred provider-based queries.

---

## IEnumerable & IEnumerator

- `IEnumerable` is the base interface for all non-generic collections; `IEnumerable<T>` is the generic one. It supports `foreach` semantics.
- IEnumerable has 1 method: `IEnumerator GetEnumerator();`
- IEnumerator has 2 methods + 1 property: `MoveNext()`, `Reset()`, `Current`.
- Simple iteration over a non-generic collection.
- You can implement custom iteration logic.
- If manually iterating, always dispose of the IEnumerator object.
- `IQueryable` / `IQueryable<T>` inherits `IEnumerable` / `IEnumerable<T>`.
- IQueryable is for querying data providers (e.g. LINQ to SQL) and supports deferred execution.

```csharp
public interface IEnumerable
{
    IEnumerator GetEnumerator();
}

public interface IEnumerable<out T> : IEnumerable
{
    IEnumerator<T> GetEnumerator();
}

public interface IEnumerator
{
    object Current { get; }
    bool MoveNext();
    void Reset();   // rarely used, may throw NotSupportedException
}

interface IEnumerator<out T> : IEnumerator, IDisposable
{
    T Current { get; }
}
```

| Member | Meaning |
|---|---|
| `GetEnumerator()` | Returns an enumerator that can iterate over the collection |
| `Current` | Collection element at the current position of the enumerator. Initial position is before the first element (-1) |
| `MoveNext()` | **True** if successfully advanced to the next element, **False** if not. The first call moves to the first element (index 0) |
| `Reset()` | Sets the enumerator to its initial position, before the first element. Useful only in manual iteration; you need to call it explicitly. `foreach` does not call `Reset()`, it just creates a new enumerator |

### To enable custom foreach iteration in your own class

1. Create a class that implements `IEnumerable`.
2. Create a class that implements `IEnumerator`.
3. `IEnumerable` implements `GetEnumerator()`, which returns an instance of IEnumerator ✅
4. `IEnumerator` implements `Current` (a property, not a method) ✅, `MoveNext()` ✅, `Reset()` ✅

### Code

```csharp
using System;
using System.Collections;
using System.Collections.Generic;

namespace DesignPattern.CSharp
{
    public class BaseRestaurant
    {
        public string Name { get; set; }
        public bool IsOpened { get; set; }

        public BaseRestaurant(string name, bool isOpened)
        {
            Name = name;
            IsOpened = isOpened;
        }
    }

    // IEnumerable: returns the custom enumerator
    class RestaurantEnumerableForOpenFlag : IEnumerable
    {
        private readonly List<BaseRestaurant> restaurants;

        public RestaurantEnumerableForOpenFlag(List<BaseRestaurant> restaurants)
        {
            this.restaurants = restaurants;
        }

        public IEnumerator GetEnumerator()
        {
            return new OpenRestaurantsEnumerator(restaurants);
        }
    }

    // IEnumerator: filters only opened restaurants
    public class OpenRestaurantsEnumerator : IEnumerator
    {
        private readonly List<BaseRestaurant> _restaurants;
        private int _position = -1;

        public OpenRestaurantsEnumerator(List<BaseRestaurant> restaurants)
        {
            _restaurants = restaurants;
        }

        public bool MoveNext()
        {
            _position++;
            while (_position < _restaurants.Count)
            {
                if (_restaurants[_position].IsOpened)
                    return true;
                _position++;
            }
            return false;
        }

        public void Reset()
        {
            _position = -1;
        }

        public object Current
        {
            get
            {
                if (_position == -1 || _position >= _restaurants.Count)
                    throw new InvalidOperationException();
                return _restaurants[_position];
            }
        }
    }

    class Program
    {
        public static void Main1(string[] args)
        {
            List<BaseRestaurant> restaurants = new List<BaseRestaurant>
            {
                new BaseRestaurant("Pizza", true),
                new BaseRestaurant("Hamburger", false),
                new BaseRestaurant("Bread", true)
            };

            var restaurantsFinal = new RestaurantEnumerableForOpenFlag(restaurants);

            foreach (BaseRestaurant restaurant in restaurantsFinal)
            {
                Console.WriteLine(restaurant.Name);
            }
            //Output: Pizza and Bread only
        }
    }
}
```

### Why .NET needs both IEnumerable and IEnumerator

If a collection only implemented IEnumerator (`MoveNext()`, `Current`, `Reset()`), it would act as its own iterator, causing two key problems:

1. **Multiple iterations**: if you run multiple `foreach` loops over the same collection simultaneously, they'd share the same state (same `Current` position), causing conflicts and incorrect results. Two `foreach` loops on a List would interfere, as both would move the same iterator, leading to unpredictable behavior. A collection implementing IEnumerator directly would track its own iteration state, so you couldn't easily start a new iteration without affecting existing ones or the collection itself.
2. **Resetting iteration**: with only IEnumerator, resetting (via `Reset()`) would alter the collection's single iterator state, potentially breaking other ongoing iterations or requiring manual resets, which is error-prone.

**Solution with IEnumerable:** `GetEnumerator()` creates a **new, independent IEnumerator** each time it's called. This allows multiple `foreach` loops to work independently and enables fresh iterations without manual resets, making iteration flexible and robust.

---

## IEnumerable vs List 1.1 (deferred execution)

- `IEnumerable` only creates a query but does not execute it (behind the scenes expression trees are used).
- Evaluation of the result is **DEFERRED UNTIL CALLING ToList() / First()**.
- The `List` method takes the prepared query and executes it against the source of data.
- With `IEnumerable`, you give the compiler a chance to defer work until later, possibly optimizing along the way.
- If you use `ToList()` you force the compiler to reify the results right away.
- This way you have the possibility to do many things with that query without touching the data (in this case data in the list).
- IEnumerable is read-only and List is not.

```csharp
public class Demo1
{
    public Demo1()
    {
        var names = new List<string> { "Akshay", "Akshata", "Yash", "Yashraj" };

        var startingWithA = names.Where(x => x.StartsWith("A"));
        var startingWithY = names.Where(x => x.StartsWith("Y"));

        // updating existing list
        names[0] = "Yamini";

        // Guess what should be printed before continuing
        // expect : Akshay Akshata
        // actual : Akshata
        Console.WriteLine(startingWithA.ToList());

        // expect : Yash Yashraj
        // actual : Yash Yashraj Yamini
        Console.WriteLine(startingWithY.ToList());
    }
}
```

The query is evaluated when `ToList()` runs, so it sees the updated list ("Akshay" was replaced by "Yamini").

The same demo with `IEnumerable<string> names = new List<string> { "Akshay", "Akshata", "Yash", "Yashraj" };` behaves the same way.

---

## IEnumerable vs List 1.2 (Find vs FirstOrDefault)

**Facts**
- `Where()` is in IEnumerable.
- `FirstOrDefault()` always executes a query on the database.
- `Find` is available in two ways:
  - `List<T>.Find` : `public T? Find(Predicate<T> match);` relies on a for loop.
  - `DbSet<T>.Find` : `public virtual TEntity Find(params object[] keyValues);` accepts primary key values only.
- `FirstOrDefault` relies on foreach.
- For `List<T>`, FirstOrDefault and Find behave the same, no major difference.
- `DbSet<T>.Find` first checks the ChangeTracker (in-memory cache); if not found, it queries the database.
- `Find()` can be up to 1000% faster than `Where` with `FirstOrDefault()` in DbContext (it is more complicated internally).
- So in DbContext always prefer `Find` over `FirstOrDefault`, but Find only takes the PK.

```csharp
using (var context = new EFDb())
{
    context.Database.Log = (string msg) => { Console.WriteLine(msg); };

    // load all data having empId less than 5 in memory
    var people = context.Employees.Where(p => p.empid <= 5).ToList();

    Console.WriteLine("FirstOrDefault");
    // 'query1' is sent to the database, despite the fact that the entity we are looking
    // for already exists in context.
    var query1 = context.Employees.FirstOrDefault(p => p.empid == 1);

    Console.WriteLine("Find 1");
    // 'query2' uses Find method.
    // Asks first the database context (in memory). Entity is already loaded, so it returns
    // it without querying the database.
    // 'Query2' is not sent to the database, because this entity already exists in our context.
    var query2 = context.Employees.Find(1);

    Console.WriteLine("Find 6");
    // 'query3' uses Find method.
    // At first it checks if the required entity is already loaded into the in-memory
    // database context. Entity is not loaded yet, so it asks the database using the
    // Primary Key; the required entity does not exist in our context yet, therefore the
    // query is sent to the database.
    var query3 = context.Employees.Find(6);
}
```

---

## IQueryable

- In EF, LINQ queries on `IQueryable` (e.g. `DbSet`) are **not executed when defined**.
- EF's IQueryable provider (e.g. DbSet) captures the LINQ query as an **expression tree**.
- When the query is materialized (e.g. `ToList()`), EF translates the expression tree to SQL and executes it against the database. It is executed only when the results are enumerated (e.g. via `ToList()`, `FirstOrDefault()`, or `foreach`).

## .AsQueryable()

- `.AsQueryable()` is a LINQ extension method that converts an `IEnumerable<T>` (in-memory collection, like `List<T>`) to an `IQueryable<T>`.
- Role: enabling it to be treated as a queryable source for EF or other query providers.
- True: `.AsQueryable()` converts an `IEnumerable<T>` to `IQueryable<T>`.
- ❌ False: it does **not** make it execute on the database server. The query still runs in memory if the original data source is a `List<T>`, because the underlying data source is still an in-memory collection. It does not enable deferred execution on the database side.

```csharp
var list = new List<int> { 1, 2, 3 };
var query = list.AsQueryable().Where(x => x > 1); // IQueryable<int>
// Even though query is an IQueryable<int>, the filtering (Where(x => x > 1))
// happens in memory, not on a database server.
```

**When does query execution happen on the database?**
The original source must be a true IQueryable provider, such as Entity Framework's `DbSet<T>`:

```csharp
var query = dbContext.Users.Where(x => x.Age > 25); // Executes on the database
```

Here `dbContext.Users` is an `IQueryable<User>`, so the filtering (`Where(x => x.Age > 25)`) translates into SQL and executes server-side.

**So what's the use of .AsQueryable()?**
- It's useful in generic methods and reusable LINQ extension methods.
- When you don't know if the data source is an `IEnumerable<T>` or `IQueryable<T>`, you can use `.AsQueryable()` to allow uniform querying.
- Enabling dynamic query composition.
- If the source is an `IQueryable<T>`, such as an EF Core `DbSet<T>`, it continues to defer execution until needed. If the source is an in-memory collection, it still runs in memory.

```csharp
public static IQueryable<T> ApplyFilter<T>(IEnumerable<T> source, Func<T, bool> filter)
{
    return source.AsQueryable().Where(filter).AsQueryable();
}
```

**Key takeaways**
- `.AsQueryable()` allows writing consistent LINQ queries that work with both `IEnumerable<T>` (in-memory) and `IQueryable<T>` (database queries).
- It does not make `IEnumerable<T>` execute on a database.

---

Version notes in the original page: EF Core 8.0 (November 2023), .NET 9 (November 2024), C# 14 (November 2024).

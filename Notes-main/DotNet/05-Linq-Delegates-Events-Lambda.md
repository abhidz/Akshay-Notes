# LINQ, Delegates, Events, Lambda

> Source: CSharp.one

---

## Page: Linq

**Eager vs lazy**
- Eager: `Count`, `Avg`, `Min`, `Max`, `ToList`, `foreach`
- Lazy: `Select`, `Where`, `Take`, `Skip`
- `Aggregate` (same as reduce in JS)

### SelectMany

- Projects each element of a sequence to an `IEnumerable<T>` and flattens the resulting sequences into one sequence.

```csharp
public class Subject
{
    public int Id { get; set; }
    public string SubjectName { get; set; }
}

public class Student
{
    public int Id { get; set; }
    public List<Subject> LstSubjects { get; set; }
}

var lstStudent = new List<Student>()
{
    new Student() { Id = 1,
        LstSubjects = new List<Subject>()
        {
            new Subject() { Id = 11, SubjectName = "A" },
            new Subject() { Id = 22, SubjectName = "b" },
            new Subject() { Id = 33, SubjectName = "c" }
        }
    },
    new Student() { Id = 2, /* ... */ }
};

var ls = lstStudent.SelectMany(r => r.LstSubjects);
foreach (var item in ls)
    Console.WriteLine(item.SubjectName);
```

Another example:

```csharp
class Customer
{
    public string Name { get; set; }
    public List<string> Orders { get; set; }
}

List<Customer> customers = new List<Customer>
{
    new Customer { Name = "Alice",   Orders = new List<string> { "Laptop", "Phone" } },
    new Customer { Name = "Bob",     Orders = new List<string> { "Tablet" } },
    new Customer { Name = "Charlie", Orders = new List<string> { "Monitor", "Mouse" } }
};

var allOrders = customers.SelectMany(c => c.Orders);
Console.WriteLine(string.Join(", ", allOrders));
// Output: Laptop, Phone, Tablet, Monitor, Mouse
```

### Aggregate

Performs operations on a sequence of values, reducing them to a single result (same as reduce in JS).

```csharp
collection.Aggregate(seed, (accumulator, item) => operation);
```

- `seed`: initial value (optional)
- `accumulator`: holds the ongoing result
- `item`: current element in the iteration
- `operation`: the logic applied to accumulate the result

```csharp
int sum = numbers.Aggregate((acc, num) => acc + num);
Console.WriteLine(sum);      // Output: 15 (1+2+3+4+5)

int product = numbers.Aggregate((acc, num) => acc * num);
Console.WriteLine(product);  // Output: 120 (1*2*3*4*5)

// Using seed value
int result = numbers.Aggregate(10, (acc, num) => acc + num);
Console.WriteLine(result);   // Output: 25 (10+1+2+3+4+5)
```

How it works on strings:

```csharp
var lst = new string[] { "A", "B", "C", "D" };
var res = lst.Aggregate((f, s) => f + " " + s);
Console.WriteLine(res);
```

1. First f = A and s = B
2. Then "A B" is stored in f
3. Then f = "A B", s = C
4. Then f = "A B C", s = D, and so on

### Joins

**Inner join (query syntax)**

```csharp
var innerJoinResult = from c in customers
                      join o in orders
                        on c.CustomerId equals o.CustomerId
                      select new { c.CustomerName, o.OrderId, o.Amount };
```

**Left join (query syntax, using `into` + `DefaultIfEmpty`)**

```csharp
var leftJoin = from r1 in lst1
               join r2 in lst2
                 on r1.Id equals r2.Id into te
               from r2 in te.DefaultIfEmpty()   // Handle cases where r2 is null
               select new
               {
                   r1.Id,
                   r1.Name,
                   Description = r2?.Description ?? "No Description"   // null-coalescing default
               };
```

```csharp
var leftJoinResult = from c in customers
                     join o in orders
                       on c.CustomerId equals o.CustomerId into orderGroup
                     from og in orderGroup.DefaultIfEmpty()   // Allows NULL values
                     select new
                     {
                         c.CustomerName,
                         OrderId = og?.OrderId ?? 0,
                         Amount = og?.Amount ?? 0
                     };
```

**Left join in EF Core (`LeftJoin` method)**

```csharp
var query = context.Departments
    .LeftJoin(context.Employees,
              d => d.DeptId,
              e => e.DeptId,
              (d, e) => new
              {
                  Department = d.DeptName,
                  Employee = e != null ? e.Name : "No Employee"
              })
    .ToList();
```

---

## Page: Delegates, Lambda, Func, Predicate

### Delegate

- A delegate is a type that represents references to methods with a particular parameter list and return type.
- It allows methods to be passed as parameters.
- Used for event-driven programming and callback mechanisms; also when using LINQ.

```csharp
public delegate int Operation(int a, int b);   // Delegate type

public int Add(int x, int y) => x + y;

Operation addOp = Add;                         // Delegate holds the reference to Add method
Console.WriteLine(addOp(2, 3));                // Output: 5
```

### Multicast delegates

- A multicast delegate is a delegate that can hold references to more than one method.
- It allows multiple methods to be invoked in a sequence when the delegate is called.

### Lambda expressions

- A lambda expression is a concise way to define an anonymous method (or function).
- Syntax: `(parameters) => expression`

### Action, Func, Predicate

| Type | Parameters | Returns | Example |
|---|---|---|---|
| `Action` | Up to 16 parameters | Nothing (don't return a value; a method that returns nothing) | `Action<string> printMessage = message => Console.WriteLine(message);` then `printMessage("Hello!");  // Output: Hello!` |
| `Func` | Up to 16 parameters | Always returns a value (a method that returns a value) | `Func<int, int, int> multiply = (a, b) => a * b;` then `Console.WriteLine(multiply(3, 4));  // Output: 12` |
| `Predicate` | Only a single parameter | Boolean (true or false) | `Predicate<int> isEven = x => x % 2 == 0;` |

### Generic delegate

```csharp
public delegate T Operation<T>(T a, T b);

static int Add(int x, int y) => x + y;
static string Concat(string a, string b) => a + b;

Operation<int> addNumbers = Add;
Operation<string> concatStrings = Concat;

Console.WriteLine(addNumbers(5, 10));                       // Output: 15
Console.WriteLine(concatStrings("Hello, ", "World"));       // Output: Hello, World
```

---

## Page: Events Deep Dive

- An event is a special type of delegate used to implement publish-subscribe functionality.
- It allows other objects (or methods) to subscribe to an event and automatically be notified when the event is triggered.
- See example in the design pattern project.

**Question: we can achieve everything using a delegate, so why do we need events?**

While you can achieve similar functionality using just a delegate, events are the better choice for notification-based scenarios.

**Define delegate**

```csharp
public delegate void StockPriceChangedHandler(string stockName, decimal newPrice);
```

**Delegate as a public field** ("we can do this with delegate")

```csharp
public StockPriceChangedHandler PriceChanged;   // Delegate as a public field
```

Drawbacks of using a delegate directly instead of an event:
- The delegate is public, so it can be overwritten or invoked by any external code, which can lead to bugs or security issues.
- External code can directly invoke or overwrite the delegate:

```csharp
appleStock.PriceChanged?.Invoke("AAPL", 100.00m);  // External code can invoke the delegate
appleStock.PriceChanged = null;                    // This will remove all subscribers!
```

- This breaks encapsulation and can lead to unintended behavior.

**Event**

```csharp
public event StockPriceChangedHandler PriceChanged;   // Event
```

- Events are safer because they restrict external code to only adding or removing subscribers.
- Encapsulation: can't directly invoke; can't assign (`=`) like a delegate; can't use `+=` / `-=` assignment the way a delegate field allows from outside.
- This gives a compile-time error (CTE) for the event misuse (direct invoke or `=` assign), where the delegate gives a violation only at runtime (VTE).

**Events are the preferred choice when**
- You need to notify multiple subscribers about something happening.
- You want to implement the observer pattern (publisher-subscriber model).
- You want encapsulation / event-driven programming.

**When to use a delegate directly**
- You need to pass a method as a parameter (e.g. for callbacks).
- You need fine-grained control over the delegate and don't need the encapsulation provided by events.

---

## Page: Event real use case

Entity Framework Core provides hooks (events) you can subscribe to during the lifecycle of DbContext operations. Modify entities or data before it is saved.

```csharp
public class AppDbContext : DbContext
{
    public AppDbContext()
    {
        SavingChanges += SavingChangesHandler;      // before save
        SavedChanges += SavedChangesHandler;        // after save
        SaveChangesFailed += SaveFailedHandler;     // on error
    }

    private void SavingChangesHandler(object? sender, SavingChangesEventArgs e)
    {
        // before save
    }

    private void SavedChangesHandler(object? sender, SavedChangesEventArgs e)
    {
        // after save
    }

    private void SaveFailedHandler(object? sender, SaveChangesFailedEventArgs e)
    {
        // on error
    }

    public override int SaveChanges()
    {
        return base.SaveChanges();
    }
}
```

Other real use case noted: Azure Service Bus.

# Design Patterns in .NET, and Ref / Out / In

> Source: CSharp.one

---

## Page: Design Pattern

Reference: https://learn.microsoft.com/en-us/archive/msdn-magazine/2005/july/discovering-the-design-patterns-you-re-already-using-in-net

**List down design patterns used by .NET / .NET Core**

| Pattern | What it does | Example in .NET |
|---|---|---|
| **Iterator** | Standard way to iterate over collections without exposing their underlying representation | LINQ and collection interfaces (`IEnumerable<T>` / `IEnumerator<T>`) |
| **Observer** | A Subject notifies registered Observers | Event handling in Windows Forms: a Button (Subject) notifies registered event handlers (Observers) when it is clicked |
| **Repository** | Abstracts data access logic, cleaner separation between business logic and data access | Entity Framework (EF) |
| **Factory** | Creates objects without specifying a concrete class | `DbProviderFactory` creates database connection objects; `ILoggerFactory` produces logger instances based on configuration; EF uses this pattern for creating database providers |
| **Abstract Factory** | Family of related factories | `DbProviderFactory` |
| **Builder** | Constructs complex objects step by step, fluently | `StringBuilder` (constructing strings efficiently); `ModelBuilder` (configuring models in EF); `FluentValidation` (creating validation rules in a fluent manner); Host and Application Builders (building up configuration and services fluently in ASP.NET Core) |
| **Dependency Injection** | Resolves services in a way that abstracts the creation details | Built-in Dependency Injection Container; `IServiceProvider` |
| **Decorator** | Wraps a base object to add behaviour without altering its interface | .NET Streams (`BufferedStream`, `CryptoStream`) wrap a base stream to add behaviour like buffering or encryption without altering the underlying stream interface |
| **Chain of Responsibility** | Each handler passes control along the chain until the request is handled | ASP.NET Core Middleware: each middleware component in the request pipeline passes control along the chain until the request is fully handled |
| **Mediator / Publisher-Subscriber** | Decouples the sender from the receiver by using a mediator to publish events and send commands | MediatR library in CQRS-based applications. Similar to Observer, but MediatR adds an abstraction (mediator) to decouple sender and receivers |
| **Strategy** | Swap the algorithm at runtime | Sorting in Collections (`Array`, `ArrayList`, `List<T>`) |
| **Template Method** | Base class defines the skeleton, subclasses fill in steps | `ControllerBase` class |

**Strategy in sorting**: the QuickSort algorithm remains unchanged, but by passing an `IComparer` (or using `IComparable`), you can change the comparison logic dynamically (e.g. sorting strings case-sensitively or not).

**Decorator with DI**: injecting a service like `IStudentService` / `StudentService`, we can decorate it if we want to add some dynamic behaviour.

**Iterator example (manual iteration)**

```csharp
IEnumerator enumerator = numbers.GetEnumerator();
while (enumerator.MoveNext())  // Move to the next element
{
    Console.WriteLine(enumerator.Current);  // Get the current element
}
```

---

## Page: Ref and Out and In

| Keyword | Meaning | Initialization before passing | In the method |
|---|---|---|---|
| `ref` | Pass a parameter by reference for **input and output** | Variable **must be initialized** before it is passed | Method can both read and modify the variable |
| `out` | Pass a parameter by reference for **output** | **Not required** (optional). Variables passed as out arguments do not have to be initialized before the call | Called method **must assign** a value before control leaves the method. It can assign a value but cannot read the parameter's original value before it is set (even if initialized, that value cannot be accessed inside the method) |
| `in` | Pass a parameter by reference for **input** (read-only) | Variable must be initialized before passing | Read-only: cannot be modified by the called method |

Notes:
- `ref` allows passing a reference to a variable (shared memory).
- `out` means we cannot pass a variable's value as input.
- `in` modifier is optional at the method call. It is only required in the method declaration. Both method calls are legal: `TyrInParameter(in value);` and `TyrInParameter(value);`
- **Invalid** for `in`, `ref` and `out`: async methods and iterator methods (`yield return` / `yield break`).
- Overloading: can overload a normal parameter with `ref`/`out` (`public void A(int a)` and `public void A(ref int a)`), but you **cannot overload `ref` and `out`** (`public void A(out int a)` and `public void A(ref int a)`).
- Pass by value and pass by reference behave the same for reference types like `List` and `Student` (the reference is copied; both variables point to the same location on the heap), until you reassign the variable.

References:
- https://medium.com/c-programming/passing-parameters-in-c-3e4ead58e384
- https://medium.com/c-programming/c-memory-management-part-1-c03741c24e4b

### ref

```csharp
static void Main1(string[] args)
{
    int value = 5;
    Console.WriteLine($"Inside main => Value before function call: {value}");
    Double(ref value);
    Console.WriteLine($"Inside main => Value after function call: {value}");
    // 5 5 10 10  // CHANGE PERSISTS AFTER FUNCTION CALL
    Console.ReadLine();
}

static void Double(ref int number)
{
    Console.WriteLine($"Inside function => Value before change: {number}");
    number *= 2;
    Console.WriteLine($"Inside function => Value after change: {number}");
}
```

Without `ref`, `Double(value)` with `static void Double(int number)` does not change the caller's value.

### out

```csharp
static void Main1(string[] args)
{
    int value = 5;   // initialization is optional before passing to the method
    TyrOutParameter(out value);
    Console.WriteLine($"Inside main => Value after function call: {value}");
}

static void TyrOutParameter(out int number)
{
    // Console.WriteLine(number);
    //   This will get compile time error => Use of unassigned out parameter 'number'
    // number += 10;
    //   This will also get compile time error => Use of unassigned out parameter 'number'

    number = 20;
    // Assignment - this must happen before the method can complete normally.
    // Otherwise it will get compile time error =>
    //   The out parameter 'number' must be assigned to before control leaves the current method

    Console.WriteLine($"Inside function => Value : {number}");
}
```

### in

```csharp
static void Main1(string[] args)
{
    int value = 5;
    // Variables passed as in arguments must be initialized before being passed in a method call
    TyrInParameter(in value);
    TyrInParameter(value);   // in modifier is optional at the method call
}

static void TyrInParameter(in int number)
{
    // in arguments cannot be modified by the called method.
    // number = 20;
    //   Cannot assign to variable 'in int' because it is a readonly variable
    Console.WriteLine($"Inside function => Value : {number}");
}
```

### Reference types: pass by value vs `ref` (Person example)

```csharp
public class Person
{
    public string Name { get; set; }
    public int Age { get; set; }
}

static void Main()
{
    var alice = new Person { Name = "Alice", Age = 17 };
    Console.WriteLine($"Inside main => {alice.Name}'s age before function call: {alice.Age}");

    IncrementAge(alice);
    // IncrementAge(ref alice);

    Console.WriteLine($"Inside main => {alice.Name}'s age after function call: {alice.Age}");
}

static void IncrementAge(Person person)
{
    Console.WriteLine($"Inside function => {person.Name}'s age before change: {person.Age}");
    person.Age += 1;
    person = null;
    // This initialization has no effect:
    // person and alice variables share the same location (both variables, caller and callee,
    // point to the same location of the heap). When we set person to null, the local
    // variable loses the connection to the object, but alice is a separate (copied) variable.
    Console.WriteLine($"Inside function => {person.Name}'s age after change: {person.Age}"); // EX thrown (person is null)
}
```

Same method with `ref`:

```csharp
static void IncrementAge(ref Person person)
{
    Console.WriteLine($"Inside function => {person.Name}'s age before change: {person.Age}");
    person.Age += 1;
    person = null;
    // with ref, person and alice are the same variable, so alice also becomes null
    // because normal parameter ... alice variable lost the connection to the object on the heap,
    // so we cannot access Alice's age any more.
}
```

Outputs noted by the user:

| Call | Result |
|---|---|
| `IncrementAge(alice)` | 17 17 18 18 |
| `IncrementAge(ref alice)` | 17 17 18 then Ex - Object reference not set to an instance (alice is null after the call) |

"but if we are using ref, then the value (alice) becomes null".

**Key points**
- `ref` / `out` / `in` pass by reference ("Shared Memory").
- For reference types like `List` and `Student`, changing the object's content is visible to the caller even without `ref`; `ref` is needed only to reassign the variable itself.

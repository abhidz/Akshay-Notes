# Extension Methods, Tuples, Data Structures, yield, C# 11 features, try/catch/finally, Composition vs Aggregation

> Source: CSharp.one

## Extension Methods

Code wise: `var isNull = employee1.IsNull();`
Internally: `EmployeeExtention.IsNull(employee);` It's just syntactic sugar for a static method call.

**Rules**
- You can write a method having the same signature but it will never be called: at compile time it has the lowest priority compared to instance methods.
- Can't override them.
- Extension methods cannot access private variables in the type they are extending, so the principle of encapsulation is not really being violated.

```csharp
public static class Extensions
{
    public static bool IsLengthGreaterThan(this string s, int number)
    {
        if (s == null)
            return false;
        return s.Length > number; // or Take(number).Count()
    }

    public static bool IsLengthGreaterThan<T>(this IEnumerable<T> enumerable, int number)
    {
        return enumerable.ToList().Count > number; // or Take(number).Count()
    }
}
```

(The same idea appears in the variants `IsLengthGreaterThanSpecifiedNumberStr(this string s, int number)` and `IsLengthGreaterThanSpecifiedNumber<T>(this IEnumerable<T> enumerable, int number)`.)

---

## Tuples

- A data structure that can store a fixed-size collection of elements of potentially different types.
- Like a lightweight class or object for grouping related values without the need to define a custom class.

### `Tuple` (reference type)

```csharp
var myTuple = Tuple.Create(1, "Hello", true);

// Accessing tuple elements
int num = myTuple.Item1;        // 1
string text = myTuple.Item2;    // "Hello"
bool flag = myTuple.Item3;      // true
```

You can access elements using properties like `Item1`, `Item2`, etc., up to `Item8`. If more than 8 elements are needed, you use a Tuple with more nested elements (`Rest`) or consider other collections.

**8+ elements (nested `Rest`)**

```csharp
// 8 tuples
Tuple<int, int, int> from_8_To_10 = Tuple.Create(8, 9, 10);
var from_1_To_10 = new Tuple<int, int, int, int, int, int, int, Tuple<int, int, int>>(
    1, 2, 3, 4, 5, 6, 7, from_8_To_10);

var primes = new Tuple<int, int, int, int, int, int, int, Tuple<int>>(2, 3, 5, 7, 11, 13, 17, new Tuple<int>(19));
Console.WriteLine("Prime numbers less than 20: " +
    primes.Item1 + ", " + primes.Item2 + ", " + primes.Item3 + ", " +
    primes.Item4 + ", " + primes.Item5 + ", " + primes.Item6 + ", " +
    primes.Item7 + ", " + primes.Rest.Item1);

//access : newTuples.Rest.Item3
```

### `ValueTuple` (C# 7+)

```csharp
var myValueTuple = (1, "Hello", true);
Console.WriteLine(myValueTuple.Item1);

// Named elements
var myNamedTuple = (Id: 1, Name: "Hello", IsActive: true);
Console.WriteLine(myNamedTuple.Id); // 1

// Deconstruction
(double Sum1, int Count) = (4.5, 3);
var r11 = Sum1;
var t22 = Count;
```

### As method return type

```csharp
(int min, int max) FindMinMax(int[] input)
{
    // ...
    return (5, 15);
}

var limits = FindMinMax(xs);
var res1 = limits.max;
var res2 = limits.min;
```

---

## Data Structures

### Arrays

**Multidimensional array `int[,]`**
- A single block of memory (essentially a matrix).

```csharp
int[,] multiArray = new int[3, 3] {
    // ...
};
multiArray.GetLength(0) // get row
multiArray.GetLength(1) // get col
```

**Jagged array `int[][]`**
- Individual sub-arrays can be of different length.
- Storage: non-contiguous memory; each sub-array can have a different size.
- Each sub-array HAS TO BE initialized separately.

```csharp
int[][] jaggedArray = new int[3][];
jaggedArray[0] = new int[] { 1, 2, 3 };
jaggedArray[1] = new int[] { 4, 5 };
jaggedArray[2] = new int[] { 6, 7, 8, 9 };

jaggedArray.Length     // Row
jaggedArray[i].Length  // Col
```

- Error for `int[][] arr = new int[10][20];`
- `int[10,20]` is OK, because it is initializing a single object as a matrix with 10 rows and 20 columns.

### Hashtable (non-generic)

- Collection of key-value pairs where each key is unique, and the data is stored based on the hash of the key.
- Uses a hash table internally to store elements, which provides fast lookups.
- Insertion/deletion/lookup: average O(1).
- Thread-safety: yes, thread-safe for read/write operations (but consider using `ConcurrentDictionary` for high-performance concurrency).

```csharp
Hashtable hashtable = new Hashtable();
hashtable.Add("name", "John");
hashtable.Add("age", 30);
hashtable["city"] = "New York";

// Accessing values
Console.WriteLine(hashtable["name"]); // Output: John

// Check if a key exists
if (hashtable.ContainsKey("age"))
    Console.WriteLine("Age exists.");
```

### HashSet (generic)

- A collection that stores unique elements (non key-value).
- Unordered collection (elements are not sorted).
- Does not allow duplicate elements and automatically ignores any attempt to add duplicates.
- Add/Remove/Contains: O(1) on average.

### SortedDictionary<TKey, TValue>

- Sorted collection of key-value pairs.
- Internally uses a **Red-Black Tree** (a type of self-balancing binary search tree).
- Search, insert and delete complexity: O(log n).
- Memory: Red-Black Tree nodes take more memory per element than arrays.
- Use for frequent insertions and deletions without sacrificing the performance of lookups.

### SortedList<TKey, TValue>

- Internally uses two arrays: one for keys and one for values. The keys are always kept sorted.
- Search time complexity: O(log n) due to binary search.
- Insert/Delete complexity: O(n), because inserting/removing elements involves array resizing and element shifting to maintain the sorted order.
- Memory: two arrays (for keys and values) are used, which may be inefficient compared to a tree structure.
- Use for a stable dataset and infrequent updates; when you don't need frequent insertions/deletions but require fast lookup and range-based queries.

```csharp
foreach (var kvp in dict.OrderBy(k => k.Key))
    Log($"Key: {kvp.Key}, Value:{kvp.Value}");

foreach (var kvp in sortedList)
{
    Console.WriteLine($"Key: {kvp.Key}, Value: {kvp.Value}");
}
```

### ConcurrentBag

- A thread-safe, unordered collection.
- Stores a collection of objects that can be accessed by multiple threads concurrently.
- Use when you need to store objects that can be added or removed by multiple threads without a specific order.

---

## yield keyword

- Used in the context of iterators to simplify the implementation of custom collections or sequences.
- Allows you to create an iterator method that returns an `IEnumerable` or `IEnumerator` without explicitly implementing the entire iterator pattern.
- Behind the scenes, the compiler generates a state machine (the method automatically generates the necessary state machine to handle iteration).
- It allows a method to return elements one at a time without creating a full collection in memory.

When you use `yield`, the method returns elements one at a time as you iterate over the result. This means:
- You don't fetch/process all data upfront.
- Instead, you process each item on-demand during iteration.

**Benefits**
- Lazy evaluation: elements of the sequence are generated on-demand as they are requested.
- Simplifies code.

**Prerequisites for using `yield`**
- Return type: the method must return `IEnumerable` or `IEnumerator` (or their generic forms).
- Lazy execution: the method will execute only when you iterate over the result (e.g. using `foreach`).

```csharp
public IEnumerable<int> GenerateNumbers(int max)
{
    for (int i = 0; i < max; i++)
    {
        yield return i; // Returns one number at a time
    }
}

foreach (var number in GenerateNumbers(5))
{
    Console.WriteLine(number); // Processes one number at a time
}
```

---

## C# 11 (and related features)

### Global usings (`globalusings.cs`)

```csharp
global using System;
global using System.Linq;
global using System.Collections.Generic;
```

### Records

- A powerful way to work with immutable, value-based types: defining immutable reference types that compare based on their values, not their memory addresses.
- **Value-based equality** (as opposed to reference equality, which is the default for classes): two record instances with the same values are considered equal, whether all of their properties have the same values, not whether they point to the same memory address. For classes, equality is based on reference comparison by default.
- Immutable by default, meaning their properties cannot be changed after the record is created (mutable records can still be created using `init` properties).
- Built-in implementations of `ToString()`, `Equals()`, `GetHashCode()` and `Clone()` methods.
- With-expressions (creating a modified copy of a record).
- Deconstruction (unpacking records into individual fields).
- **Positional syntax** for defining records allows a more compact way of declaring properties and their values; the compiler automatically generates the constructor, equality methods and deconstruction logic for you.

```csharp
public record Person(string FirstName, string LastName);

var person = new Person("John", "Doe");   // OR
```

```csharp
public record Person
{
    public string FirstName { get; init; }
    public string LastName { get; init; }
}

var person = new Person { FirstName = "John", LastName = "Doe" };
Console.WriteLine(person.FirstName); // Outputs: John
// person.FirstName = "Jane"; // Error: Cannot modify a property after initialization
```

### `init` accessor

- Allows init-only properties: properties can be set only during initialization (i.e. at the time of object creation, either through constructor or property initializer) and cannot be modified afterward.

### `required` members

- Allow you to enforce that certain properties must be set when an object is instantiated, either through constructor or property initializer.

### `readonly` vs `init`

`readonly` is for fields: can only be set in the constructor. `init` is for properties: can be set during object initialization or in the constructor. Both enforce immutability, but `init` makes object initializers possible and cleaner.

| Feature | `readonly` Field | `init` Property |
|---|---|---|
| Where it applies | Field only | Property (get/set) |
| When assignable | Declaration or constructor | Declaration, constructor, or object initializer |
| Can modify after creation | No | No (after initialization) |
| Syntax convenience | Requires constructor assignment | Can use object initializer |
| Typical use | Immutable fields in a class | Immutable objects with simpler syntax |

### List pattern matching

```csharp
public class Program
{
    public static void Main()
    {
        var numbers = new int[] { 1, 2, 3 };

        if (numbers is [1, 2, 3])  // List pattern matching
        {
            Console.WriteLine("Matched [1, 2, 3]");
        }

        // List pattern matching in switch statement
        switch (numbers)
        {
            case [var first, var second, _]:
                Console.WriteLine($"Matched a list with first={first}, second={second}");
                break;
            default:
                Console.WriteLine("No match");
                break;
        }
    }
}
```

### Extended property pattern

```csharp
class Person
{
    public string Name { get; set; }
    public int Age { get; set; }
}

var person = new Person { Name = "John", Age: 30 };
if (person is { Name: "John", Age: 30 })  // EXTENDED PROPERTY PATTERN
{
    Console.WriteLine("Person is John, aged 30");
}
```

(Note: the object initializer is `new Person { Name = "John", Age = 30 }`.)

### Interface can have `static abstract` method (C# 11)

```csharp
public interface IProcessor<T>
{
    static abstract T Process(T input);
}

public class StringProcessor : IProcessor<string>
{
    public static string Process(string input) => input.ToUpper();
}

string result = StringProcessor.Process("hello");
Console.WriteLine(result); // Outputs: HELLO
```

### Covariant return types (C# 9.0)

In previous versions of C# (before 9.0), you were not able to override a method with a different return type unless the return type was the same or a derived type of the original method's return type is now allowed.

```csharp
public class Base<T>
{
    public virtual T GetItem()
    {
        return default(T);
    }
}

public class Derived : Base<int>
{
    public override int GetItem()  // Covariant return type allowed in C# 9.0
    {
        return 10;
    }
}
```

---

## try / catch / finally

**Can we use `finally` without `try`?**
- ❌ No, `finally` must always follow a `try` block.

**Can we use `catch` without `try`?**
- ❌ No, `catch` must always follow a `try` block.

**Can we use `try` without `catch`?**
- ✅ Yes, but only if `finally` is present.

**Does `finally` always execute?**
- ✅ Yes, except in these cases:
  - `Environment.Exit()` is called.
  - A fatal error occurs (like `StackOverflowException`).
  - The process is forcibly terminated.

---

## Composition and Aggregation

Both represent "Has-A" relationships in Object-Oriented Programming (OOP), but they differ in **lifespan dependency** between objects.

| | Composition | Aggregation |
|---|---|---|
| Relationship type | Strong "Has-A" | Weak "Has-A" |
| Lifespan dependency | Tightly coupled, lifecycle-dependent (e.g. Car and Engine) | Loosely coupled, independent lifecycle (e.g. Team and Player) |
| Contained object | Is a field/member; owner fully controls it; dies with the owner | Is a reference; can exist independently |
| Existence | The contained object CANNOT exist without the owner (Engine is part of Car) | The contained object CAN exist without the owner (Team has Players but players can exist separately) |
| Implementation | Internal creation (`new` inside the owner), dependent | External dependency via constructor/method, independent |

- **Composition (Has-a, strong relationship)**: Definition: object contains another object, and lifetime is bound. Key: contained object cannot exist without the container.
- **Aggregation (Has-a, weak relationship)**: Definition: object contains another object, but lifetime is independent. Key: contained object can exist independently of the container.
- Aggregation = external dependency via constructor, independent; Composition = internal creation, dependent.

### Composition example

```csharp
class Engine  // Cannot exist independently
{
    public void Start() => Console.WriteLine("Engine started");
}

class Car
{
    private Engine _engine = new Engine();  // Strong ownership

    public void StartCar()
    {
        _engine.Start();
        Console.WriteLine("Car is moving");
    }
}

Car car = new Car();
car.StartCar();
// Engine started
// Car is moving
```

### Aggregation example

```csharp
class Player  // Can exist independently
{
    public string Name { get; }
    public Player(string name) => Name = name;
}

class Team
{
    private List<Player> _players = new List<Player>(); // Weak reference

    public void AddPlayer(Player player) => _players.Add(player);

    public void ShowPlayers()
    {
        foreach (var player in _players)
        {
            Console.WriteLine(player.Name);
        }
    }
}

Player p1 = new Player("Alice");
Player p2 = new Player("Bob");

Team team = new Team();
team.AddPlayer(p1);
team.AddPlayer(p2);
team.ShowPlayers();
```

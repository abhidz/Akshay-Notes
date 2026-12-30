# Generics, Interface, Static, Read-only/Constants, Boxing

> Source: CSharp.one

## Generics

- Generics allow type parameters (`T`) in classes, interfaces, methods and delegates.
- **Code reuse**: same logic works with multiple data types.
- **Type safety at compile time**: no runtime type checks or casting.
- **Eliminates boxing/unboxing**: avoids performance overhead in collections.
- Enables type safety, reusability and performance without boxing/unboxing.

### Covariance & Contravariance (`out` / `in`) (introduced in C# 9.0)

- `out` (Covariance): can return a derived type.
- `in` (Contravariance): can accept a base type.

### Generic constraints (`where`)

| Constraint | Meaning |
|---|---|
| `struct` | Must be a value type |
| `class` | Must be a reference type |
| `new()` | Must have a parameterless constructor |
| `T : BaseClass` | Must inherit from BaseClass |
| `T : Interface` | Must implement an interface |
| `where T : notnull` | For null safety in generics |
| `where T : unmanaged` | For low-level performance and interop |

- `new()` is useful for: factory patterns, dependency injection containers.
- `struct` restricts T to types that can be instantiated or assigned `default(T)` safely.

### Restrict generics to only primitive types in C#

C# does not have a direct `where` constraint for primitive types (like `int`, `double`, `bool`), but we can enforce it using type constraints and reflection (a static type check in a static constructor).

```csharp
public class PrimitiveOnly<T> where T : struct
{
    static PrimitiveOnly()
    {
        if (!IsPrimitive(typeof(T)))
            throw new InvalidOperationException("T must be a primitive type.");
    }

    private static bool IsPrimitive(Type type)
    {
        return type.IsPrimitive || type == typeof(decimal);
    }
}
```

`where T : struct`:
- Allows: `int`, `double`, `bool`, `char`, `decimal`, etc., and custom struct types.
- Does NOT allow: `string` (even though it feels like a primitive), `object`, `dynamic`, interface, class types (reference types).

---

## Property and Field (03 January 2025)

| | Field | Property |
|---|---|---|
| Access | None; directly exposes data | Provides controlled access via get/set |
| Validation | Cannot directly implement validation | Can add logic in get/set |
| Auto-implementation | Not available | `{ get; set; }` auto-generates backing field |
| Binding/Serialization | Often not supported by frameworks like WPF or EF | Fully supported for data binding and serialization |
| Future-proofing | Harder to evolve without breaking changes | Easy to modify without API changes |

---

## Array comparison: `int[,]` vs `int[][]`

| | `int[,]` (multidimensional / rectangular) | `int[][]` (jagged array / array of arrays) |
|---|---|---|
| Structure | A rectangular array with a fixed structure; all rows have the same number of columns | Each "row" can have a different length, allowing a non-uniform structure |
| Memory layout | Stored as a single contiguous block of memory, so element access is **faster** | Each sub-array is an independent object stored at different locations in memory, so **slower** |
| Initialization | Requires specifying both dimensions during initialization | Allows initializing each sub-array separately |
| Row count | `matrix.GetLength(0)` | `jagged.Length` |
| Col count | `matrix.GetLength(1)` | `jagged[i].Length` |

```csharp
int[][] jagged = new int[3][];
jagged[0] = new int[] {1, 2};
```

## `==` vs `Equals` (string, object, reference)

Note for string: always content comparison.

```csharp
Console.WriteLine(2 == 2.0);        // true
Console.WriteLine(2.Equals(2.0));   // true

object name = "John";                                   // object reference
object myName = new string("John".ToCharArray());       // content are same
Console.WriteLine(name == myName);      // False  // compares the reference identity
Console.WriteLine(myName.Equals(name)); // True   // compares the contents of the objects
```

---

## Interface

### Explicit interface implementation (two interfaces with the same method)

```csharp
interface IMaths1
{
    void Add(int a, int b);
}

interface IMaths2
{
    void Add(int a, int b);
}

public class ClsInterfaceExamples : IMaths1, IMaths2
{
    void IMaths1.Add(int a, int b)
    {
        var x = a + b;
        Console.WriteLine("interface " + nameof(IMaths1) + " " + x);
    }

    void IMaths2.Add(int a, int b)
    {
        var x = a + b;
        Console.WriteLine("interface " + nameof(IMaths2) + " " + x);
    }

    public void Add(int a, int b)
    {
        var x = a + b;
        Console.WriteLine("class method" + x);
    }
}

public class TestInterfaceExamples
{
    public static void Main()
    {
        IMaths1 maths1 = new ClsInterfaceExamples();
        IMaths2 maths2 = new ClsInterfaceExamples();
        var clsInterfaceExamples = new ClsInterfaceExamples();

        maths1.Add(5, 3);               // interface IMaths1
        maths2.Add(5, 3);               // interface IMaths2
        clsInterfaceExamples.Add(5, 3); // class method
    }
}
```

### What an interface is allowed to declare

```csharp
public delegate void MyDelegate(string message);

public interface IExample
{
    // interface only allowed below
    int Value { get; set; }                 // Property
    string this[int index] { get; set; }    // Indexer
    void DoWork();                          // Method
    event EventHandler OnChange;            // Event
    MyDelegate DelegateMethod { get; set; } // Allowed (a property of a delegate type)
}
```

- No, an interface cannot directly declare `Action`, `Func` or `Predicate` as methods.

### C# 8.0 / 11 interface features

- Interface can have abstract method (see the C# 11 note: static abstract members).
- Interface can have `static abstract` method.

### abstract vs interface

- abstract method is implicitly a virtual method; abstract method cannot be marked `virtual`.
- abstract member cannot be `static` or `private`; abstract method is always public.
- A class can extend only one abstract class, but it can take advantage of multiple interfaces.
- class allows you to create functionality that subclasses can implement or override.
- interface only allows you to define functionality, not implement it.
- interface means a contract to interact with multiple code modules (e.g. WCF uses interfaces to define Service Contracts).

---

## Static Class

`Static class [ all static | even ctor is also static and no parameter | ctor only once when any static member is accessed | only default ctor ]`

- Static class used when convenient container for sets of methods that just operate on input parameters and do not have to get or set any internal instance fields (e.g. `System.Math`).
- Static class is loaded by the .NET runtime when the program that references this static class is loaded.
- Remains in memory for the lifetime of the application domain in which your program resides.
- Cannot contain an instance constructor (no normal ctor: how would it take a parameter?).
- No instance methods, no instance fields.
- NO SUPPORT FOR STATIC LOCAL VARIABLES.
- Beginning with C# 8.0, we can have a **static local function**: a static local function can't capture local variables or instance state.
- Beginning with C# 9.0, we can have a **static modifier on a lambda expression or anonymous method**: a static lambda or anonymous method can't capture local variables or instance state.

```csharp
public static class StaticClass
{
    public static string Name { get; set; }

    // NO INSTANCE METHODS
    //public string GetDetails(string name, string branch)
    //{
    //    return "Name: " + name + " Branch: " + branch;
    //}

    public static string GetDetails1(string name, string branch)
    {
        return "Name: " + name + " Branch: " + branch;
    }

    // public int Id { get; set; }   // XXXXXXXX COMPILE TIME ERROR!!!!!!!

    //public StaticClass(int j)      // XXXXXXXX COMPILE TIME ERROR!!!!!!! No normal ctor. How will it take a parameter?
    //{
    //    Console.WriteLine("para Ctor called with : " + j);
    //}

    static StaticClass()
    {
        Console.WriteLine("Static Ctor called");
        Name = "A1";
        Name = "A2";
        //Id = 5; // XXXXXXXX COMPILE TIME ERROR!!!!!!! can't
    }
}
```

## Static members in a normal class (NormalClassWithStatic)

```csharp
public class NormalClassWithStatic
{
    static NormalClassWithStatic()  // can't access normal fields, only static fields
    {
        //Id = 5; // XXXXXXXX COMPILE TIME ERROR!!!!!!!
    }

    public NormalClassWithStatic(int j)
    {
        Console.WriteLine("para Ctor called with : " + j);
    }

    public static string StaticMethod(string name, string branch)
    {
        return "Name: " + name + " Branch: " + branch;
    }

    public string NonStaticMethod(string name, string branch)
    {
        return "Name: " + name + " Branch: " + branch;
    }

    //public static void Main()
    //{
    //    Console.WriteLine(StaticClassWithStatic.GetDetails1("A", "B"));
    //    NormalClassWithStatic obj = new NormalClassWithStatic(1);
    //    Console.WriteLine(obj.NonStaticMethod("A", "B"));
    //    NormalClassWithStatic ob = new NormalClassWithStatic(2);
    //    Console.WriteLine(ob.NonStaticMethod("AA", "BB"));
    //}
}
```

---

## Static Constructor

A static constructor can exist in both a normal class and a static class, but there are key differences in behavior. A static constructor is a special constructor that initializes static data members of a class.

**Rules**
- ✅ No parameters: a static constructor cannot take parameters.
- ✅ No access modifiers: it must not have `public`, `private` or `protected`.
- ✅ Runs before any static member is used: ensures static fields are initialized before use.
- ✅ Automatically invoked: it runs once per type, when the class is first accessed (when the first static member is accessed). It executes before any instance is created.
- If no static member is used, it may never execute.
- The static constructor initializes static fields and runs only once.
- ❌ Trying to call it manually (`Example.StaticConstructor()` is not possible).
- ❌ Expecting multiple executions: it runs only once per application domain.
- ❌ Adding parameters (common mistake).

**Why can't it access instance members?**
- Instance variables belong to an object, but the static constructor runs without an object (no instance exists yet; it runs before any instance is created).

**Static constructor in a normal class**
- A normal class can have both static members and instance members.

```csharp
public class NormalClass
{
    public static int StaticValue;   // Static variable
    public int InstanceValue;        // Instance variable

    static NormalClass() // Static Constructor
    {
        StaticValue = 10;  // ✅ Allowed
        // InstanceValue = 5; // ❌ Not allowed (no instance exists yet)
    }

    public NormalClass(int value)
    {
        InstanceValue = value;
    }
}
```

**Static constructor in a static class**
- Everything inside a static class must be static; it can only contain static members.
- No instance variables exist, so there's no confusion. A static class cannot have instance members at all.

```csharp
public static class StaticClassExample
{
    public static int StaticValue;
    // public int InstanceValue; // ❌ No instance variables in a static class

    static StaticClassExample()
    {
        StaticValue = 100; // ✅ Allowed
        // InstanceValue = 5; // ❌ No instance variables in a static class
    }
}
```

---

## Read only / static / constants (23 November 2023)

| | `const` (constant) | `readonly` instance field | `static readonly` field |
|---|---|---|---|
| Value known | Must have a value at compile time (you can have e.g. `3.14 * 2`, but cannot call methods) | Assigned at runtime (or assigned at compile time and changed at runtime) | Evaluated when code execution hits class reference; value is evaluated by the time the static constructor is done |
| Where it can change | Never | Only in the constructor (can't be changed in normal functions); value can differ per constructor call | Only in the static constructor (change only once at runtime) |
| Per object | Static by default (access by `ClassName.ConstantName` [IMP]) | Each object instance can have a different value; evaluated when instance is created | One value for the type |
| Initialization | Must have a value | Must have a set value by the time the non-static constructor exits; if un-initialized then the default value of the data type | If un-initialized then the default value of the data type |
| Other | Can be used in attributes; types: integer, float, int, byte, double (numeric constants in .NET framework) | `readonly` for reference types only makes the reference read-only, not the values | |

- `readonly` is always a field, not a property.

## Boxing and Unboxing

- Boxing: the process of converting a value type to a reference type (`object` or any interface type implemented by this value type). Used to store value types in the garbage-collected heap.
- Boxing is implicit.
- When the CLR boxes a value type, it wraps the value inside a `System.Object` instance and stores it on the managed heap. Boxing a value type allocates an object instance on the heap and copies the value into the new object.
- Unboxing: attempting to unbox a reference to an incompatible value type causes an `InvalidCastException`. Attempting to unbox null causes a `NullReferenceException`.

```csharp
object obj = 10;
object obj1 = "10";
var v = obj.GetType();   // System.Int32
var v1 = obj1.GetType(); // System.String
```

**Performance overhead while boxing and unboxing**
- Copying of data: the value type is copied into the heap, and unboxing involves extracting the value from the heap and converting it back.
- Memory allocation: boxing creates a heap object, which is slower than stack allocation.
- Garbage collection pressure: since boxed values are stored in the heap, they contribute to GC overhead. This can increase memory usage and GC frequency.

## Enum: you can't add a method, but use an extension method

- We can't add a method to an enum BUT to add functionality to an enumeration type, create an extension method.
- Enums can have the same value in the enum type.

```csharp
enum Duration { Day, Week, Month };

static class EnumDurationExtensionsMethod
{
    public static DateTime From(this Duration duration, DateTime dateTime)
    {
        switch (duration)
        {
            case Duration.Day:   return dateTime.AddDays(1);
            case Duration.Week:  return dateTime.AddDays(7);
            case Duration.Month: return dateTime.AddMonths(1);
            default: throw new ArgumentOutOfRangeException(nameof(duration));
        }
    }
}
```

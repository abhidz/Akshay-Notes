# Composition, Aggregation, Shadowing, Factory, Q&A and more

> Source: CSharp.one (pages Composition and Aggregation, Example, QNA 2/3/4/5, Object class, AsyncAwait 1, Memory Management part pages)

---

## Composition and Aggregation

### 105: Composition vs Aggregation vs Association

| | Composition | Aggregation | Association |
|---|---|---|---|
| Relationship | Strong "has-a", strongest relationship with ownership | Weaker "has-a", objects can exist independently | General relationship, no ownership or dependency |
| Ownership | Strong ownership (parent controls the lifecycle; contained object dies with container) | No ownership (parent does not manage its lifecycle) | No ownership (objects simply know about each other) |
| Lifetime | Contained object's lifetime depends on container | Contained object's lifetime is independent | No impact on lifetime of related objects |
| Cardinality | Typically one-to-one or one-to-many | Typically one-to-many or many-to-many | Can be one-to-one, one-to-many, many-to-many; bidirectional or unidirectional |
| Example | Car -> Engine | Department -> Employee | Student -> Course |

### What is a Composition Relationship?

Composition is a strong "has-a" relationship where the lifetime of the contained object depends on the containing object. If the Car is destroyed, the Engine is also destroyed because the car owns the engine.

```csharp
class Engine { }
class Car
{
    private Engine engine; // Car owns Engine

    public Car()
    {
        engine = new Engine(); // Engine is created when Car is created
    }
}
```

### 103: Explain Aggregation?

Aggregation is a weaker "has-a" relationship where one object uses another but doesn't own it. The child object can exist independently. A Department has Employees, but the Employee can exist independently of the Department. If the Department is destroyed, Employee can still exist.

```csharp
class Employee { }
class Department
{
    private List<Employee> employees; // Department has Employees, but doesn't own them
}
```

### 104: Explain Association?

Association is a general relationship between two objects where one object is related to another. No ownership: objects simply know about each other. Can be one-to-one, one-to-many or many-to-many, and bidirectional or unidirectional. Example: a Student can be enrolled in many courses, and a course can have many students.

```csharp
class Student { }
class Course
{
    private List<Student> students; // Association: Course has Students, no ownership
}
```

### Example of Composition vs Aggregation

```csharp
// Composition: Car "owns" Engine.
public class Car
{
    private Engine _engine;
    public Car()
    {
        _engine = new Engine();
    }
    public void StartCar() => _engine.Start();
}

// Aggregation: Car doesn't own Engine.
public class Car
{
    private Engine _engine;
    public Car(Engine engine)
    {
        _engine = engine; // Car depends on Engine but doesn't own it.
    }
}
```

---

## Shadowing (Change Behavior in Derived Class / Hiding Members)

- Shadowing: when a derived class redefines a member (method, property, or field) with the same name as one in the base class.
- Typically used when you want to redefine a base class member in a derived class but don't want to call the base class version, and you don't want to change the base class method signature (i.e. you don't need overriding).
- The `new` keyword is typically used to explicitly indicate shadowing; use `new` if hiding is intended (virtual or non-virtual, both cases).
- The `virtual` keyword declares a method, property or event in a base class that can be overridden in a derived class. Supports polymorphism and inheritance.
- Abstract method is virtual by default.

```csharp
class BaseClass
{
    public void Display() { Console.WriteLine("BaseClass Display"); }
}

class DerivedClass : BaseClass
{
    // The Display method in DerivedClass shadows the method in BaseClass.
    public new void Display() { Console.WriteLine("DerivedClass Display"); }
}
```

Full example (hide vs override):

```csharp
class BaseClass
{
    public void Method1() { Console.WriteLine("BaseClass Method2"); }
    public virtual void Method2() { Console.WriteLine("BaseClass virtual Method3"); }
    public virtual void Method3() { Console.WriteLine("BaseClass virtual Method4"); }
    public virtual void Method4() { Console.WriteLine("BaseClass virtual Method5"); }
}

class DerivedClass : BaseClass
{
    public void Method1() { Console.WriteLine("DerivedClass Method2"); }
    public override void Method2() { Console.WriteLine("DerivedClass override Method3"); }
    public new void Method3() { Console.WriteLine("DerivedClass virtual Method4"); }
    public void Method4() { Console.WriteLine("DerivedClass virtual Method5"); }
}

internal class Class1
{
    static void Main()
    {
        BaseClass b1 = new DerivedClass();
        b1.Method1(); // BaseClass Method2
        b1.Method2(); // DerivedClass override Method3
        b1.Method3(); // BaseClass virtual Method4
        b1.Method4(); // BaseClass virtual Method5
        Console.WriteLine("--------");
    }
}
```

---

## Initializers and constructor execution order

When does a static constructor fire? The static constructor is called once when the class is first accessed, either by creating an instance or accessing any static members (fields, methods, properties).

Order of execution:
1. Static field initializers (if any)
2. Static constructor
3. Instance field initializers (if any)
4. Instance constructor

```csharp
class Demo
{
    // Static field initializer
    static int staticField = Print("1. Static Field Initializer");

    // Instance field initializer
    int instanceField = Print("3. Instance Field Initializer");

    // Static constructor
    static Demo()
    {
        Print("2. Static Constructor");
    }

    // Instance constructor
    public Demo()
    {
        Print("4. Instance Constructor");
    }

    static int Print(string message)
    {
        Console.WriteLine(message);
        return 0;
    }
}

class Program
{
    static void Main()
    {
        Console.WriteLine("Creating first instance:");
        Demo d1 = new Demo();
        Console.WriteLine("\nCreating second instance:");
        Demo d2 = new Demo();
    }
}
```

Output: first instance prints 1, 2, 3, 4. Second instance prints only 3, 4 (static parts run once).

---

## Factory Pattern + Abstract Factory + Factory Method

**Factory pattern:** encapsulates object creation. Provides a single method that creates and returns a concrete object based on a parameter (string, enum, etc.). Returns concrete classes.
- Normal factory example: `IMobile` with `void Call()`, implementation classes `AndroidPhone` and `IPhone`.
- `MobileFactory` has `GetMobile(string type)` which returns Android or iPhone based on the parameter.
- Delegates object creation to subclasses using a single factory method.

**Factory method:** the creation method is abstract, subclasses decide.

```csharp
abstract class MobileFactory
{
    // Factory Method
    public abstract IMobile CreateMobile();

    public void MakeCall()
    {
        var mobile = CreateMobile();
        mobile.Call();
    }
}
```

The abstract class is the main part; concrete factories are `AndroidFactory` and `IPhoneFactory`, which do `return new AndroidPhone()` etc.

**Abstract Factory pattern:** a higher-level pattern that provides an interface for creating families of related or dependent objects without specifying their concrete classes.
- Key idea: the factory itself is abstract; multiple concrete factories implement it.
- `IMobileFactory` has methods returning `ISmartPhone GetPhone()` and `INormalPhone GetPhone()`. Each of these interfaces can have multiple implementations like Samsung, HTC, iPhone.
- A normal factory returns an `IMobileFactory`, which again contains interface references. These objects are part of a "family" of related products.
- Always returns interfaces/abstract classes (abstractions) because it deals with families of related objects, whereas the factory pattern returns concrete classes.

### Is DI a Factory Pattern?

- DI and the Factory pattern both involve the creation of objects.
- Factory pattern is focused on encapsulating object creation (should have: centralize object creation with varying logic).
- DI is focused on injection of dependencies and is not encapsulating complex creation logic.
- When centralized object creation isn't a Factory pattern: if the object creation is simply moved to a single class or method but doesn't vary based on context, configuration or parameters.

---

## Stack and Heap Q&A

**How many stacks and heaps are created for an application?**
- When you run your application (MyApp.exe), the OS creates one process. A process is an instance of a running program. It contains its own memory space (heap + stacks) and OS resources (file handles, sockets, etc.).
- Stack: one stack per thread. Main thread has its own stack; every additional thread you create gets its own stack. Used for local variables, method calls and return addresses; follows LIFO.
- Heap: single heap per application (shared by all threads), storing dynamic allocations (objects, arrays). Technically one or multiple heaps (managed heap, large object heap, optionally multiple heaps on server GC).
- Structures (value types) are normally created on the stack; they are created on the heap when boxed or used as part of a reference type (e.g. a class).
- Heap is used for reference types and memory allocated dynamically with `new`.

| | Stack | Heap |
|---|---|---|
| Managed by | Automatic: managed by the system | Managed by Garbage Collector (automatic in C#, manual in unmanaged languages) |
| Deallocation | Automatic | When the GC runs, not predictable. No manual intervention at all |

**Can we see heap memory?** Not directly, but there are tools like Visual Studio Diagnostic Tools, CLR Profiler, or dotMemory.

### Weak and strong reference

```csharp
class MyClass
{
    public MyClass()
    {
        Console.WriteLine("MyClass object created");
    }
}

MyClass myObj = new MyClass();
// Create a weak reference to the object
WeakReference weakRef = new WeakReference(myObj);

// Check if the object is still alive
Console.WriteLine(weakRef.IsAlive);  // True - the object is still alive

// Nullify strong reference to the object
myObj = null;
// Force garbage collection to collect the object
GC.Collect();

Console.WriteLine(weakRef.IsAlive);  // False - the object may have been collected
```

---

## Generics constraints and thread-safety Q&A (08 February 2025)

### What is `T : class`, `where T : struct`, and `where T : new()` in generics?

| Constraint | Meaning | Notes |
|---|---|---|
| `where T : class` (reference type constraint) | Restricts T to reference types (class, interface, delegate, array) | Allows null assignments. Best for: ensuring T is a reference type, e.g. repositories, services |
| `where T : struct` (value type constraint) | Restricts T to value types (struct, enum, bool, int, etc.) | No null allowed (except `Nullable<T>`). Best for: performance-sensitive code, avoiding boxing/unboxing |
| `where T : new()` (default constructor constraint) | Ensures T has a parameterless constructor (`new T()` is valid) | If T only has a parameterized constructor, `new T()` is a compile-time error. Cannot be combined with `where T : struct` (structs always have a default constructor). Best for: creating instances dynamically (factories, deserialization) |

```csharp
void Process<T>(T item) where T : struct
{
    // T obj = null; // Error (value types can't be null)
}

void CreateInstance<T>() where T : new()
{
    T obj = new T(); // Allowed (ensures parameterless constructor)
}
```

Can we combine? Yes: generic method that only accepts reference types implementing `IEntity`:

```csharp
public void ProcessEntity<T>(T entity) where T : class, IEntity
{
    Console.WriteLine("Processing entity...");
    entity.GetDetails(); // Can access IEntity methods
}
```

(See example in Visual Studio.)

### `lock` vs `volatile`

**lock (exclusive access, blocks other threads)**
- Provides mutual exclusion by blocking other threads from accessing a critical section.
- Only one thread can enter at a time, preventing race conditions.
- Best for: protecting shared resources (lists, dictionaries).

```csharp
private object _lockObj = new object();
lock (_lockObj)
{
    // Critical section (only one thread at a time)
}
```

**volatile (ensures latest value visibility)**
- Ensures the latest value of a field is always read from and written to main memory (prevents CPU caching optimizations).
- Does NOT provide atomicity or prevent race conditions.
- Only works on fields, not local variables.
- Best for: simple flags/signals across threads.

### `Lazy<T>`

- Provides thread-safe initialization of an object without needing explicit locks.
- When you declare a `Lazy<T>`, the instance is not created until first accessed (lazy initialization).
- Ensures the object is initialized only once, even if multiple threads access it concurrently.
- Thread-safe by default, so no explicit locks for initialization.
- Eliminates the need for the double null check, i.e. eliminates double-checked locking.
- Simpler code: reduces boilerplate, `Lazy<T>` handles thread-safety and initialization.

### `typeof(T)` vs `GetType()`

Use `typeof(T)` when you need static type information at compile time. Use `GetType()` when you need the actual runtime type of an object.

### `Span<T>`

- A stack-allocated type that provides a safe, memory-efficient way to work with contiguous regions of memory without copying data.
- Can create a "view" over existing memory instead of copying.
- Lives on the stack, reducing GC pressure. No heap allocations, avoids unnecessary copies.
- Particularly useful for high-performance scenarios such as parsing, slicing and working with large datasets.

```csharp
int[] numbers = { 1, 2, 3, 4, 5 };
int[] slice = numbers[1..3];                  // Creates a new array (heap allocation)
Span<int> slice2 = numbers.AsSpan(1, 2);      // No copy, just a view
```

---

## Object class

- `System.Object` provides basic functionality (e.g. `MemberwiseClone`, `Finalize`).
- Interesting thing: this class is **partial**. From .NET Core and .NET 5+, `System.Object` is marked as partial.
- The actual implementation is split into:
  - Managed C# code (in the dotnet/runtime repo), e.g. runtime optimizations (main)
  - Unmanaged C++ code (inside CoreCLR and Mono): platform-specific implementations
- Why: `System.Object` needs different implementations for Windows, Linux, macOS and different CPU architectures (x86, ARM, etc.). Some methods (like `Finalize()`, `MemberwiseClone()`) might be natively implemented in C++/Assembly for better performance.
- In short: 1 file has managed C# code functions while the other has the runtime part (CoreCLR, Mono, etc.). Being partial helps bridge the gap between managed and unmanaged code seamlessly.
- Note: the `partial` keyword has no effect at runtime; it is purely a source code organizational tool.

---

## AsyncAwait 1 (notes on scalability, concurrency, parallelism)

**Key benefit of async server-side code: increased SCALABILITY. Performance is not the key benefit.** (applies to server side and client side)

**Scalability:** the capability of a system, network, or process to handle a growing amount of work, or its potential to be enlarged to accommodate that growth.
- **Vertical:** adding memory, CPU power.
- **Horizontal:** adding more servers; REST is stateless so it has no effect.
- Async code improves vertical scalability on the server side. Write the API in such a way that resource utilization is improved, i.e. async code.

**In API context**
- Web server provides a thread pool and distributes threads among requests. One request can be handled by different threads and one thread can handle different requests.
- Handling a request requires a thread from the thread pool; an API call can be DB/network, i.e. an I/O call.
- Web server can handle multiple requests in the same time frame.

**Sync request (normal, without async/await)**
- One thread per request, which handles the full request.
- Thread is blocked until the I/O call finishes, so it is not available for other requests. For another API call we need a 2nd thread; after some time an API call has to wait until a thread is available.
- At this time the client is experiencing slowdown, and those 2 threads are just waiting for data, not doing anything.

**Async request**
- This time it is handled asynchronously: instead of blocking the thread during the I/O call, the thread is returned to the thread pool.
- When the I/O call finishes it requires a thread; meanwhile the returned threads can process other requests.

**Questions to decide**
- Will my code be waiting for a task to be completed before continuing? -> I/O bound work (file system, DB operations, network calls) -> use async.
- Will my code be performing expensive computation? -> computational bound work (CPU, expensive business algorithm) -> don't use async on the server side for computational bound work.

**Terms**

| Term | Meaning |
|---|---|
| Thread | Basic unit of CPU utilization; lightweight process |
| Concurrently | Tasks progress during the same time period but not necessarily at the exact same moment (e.g. multitasking on a computer). Cooking while listening to a podcast: both during the same hour, you alternate focus |
| Simultaneously | Tasks happening at the exact same moment (e.g. two people speaking at the same instant); two threads in progress at the same time moment |
| Multithreading | One single CPU / single core can execute multiple threads concurrently; this is not possible simultaneously for one core. In API context: achieved using a server with a multicore processor (then 2 threads run simultaneously) |
| Parallelism | Condition that exists when 2 threads are making progress at the same time; set of work that has to be executed so they can execute concurrently |

Concurrent does NOT mean they are running simultaneously.

Other points:
- SynchronizationContext determines if the continuation runs on the same thread (UI thread in WPF/WinForms).
- `ValueTask<T>` avoids allocation for lightweight operations; `Task<T>` uses heap allocation (extra overhead).

---

## Memory management / Garbage Collector fundamentals

Notes from "Memory Management Part 1/2/3", "Garbage Collector", "Menory Mangement" pages. Reference: https://docs.microsoft.com/en-us/dotnet/standard/garbage-collection/fundamentals

### GC fundamentals

- The garbage collector serves as an automatic memory manager: it manages allocation and release of memory for your application, reclaims objects no longer being used, clears their memory and keeps memory available for future allocations. Allocates objects on the managed heap efficiently.
- Provides memory safety by making sure an object cannot use the content of another object.
- As a developer you work only with virtual address space and never manipulate physical memory directly. The GC allocates and frees virtual memory for you on the managed heap.

**Virtual memory:** abstract layer over physical RAM and disk paging file; allows apps to use more memory than physically available. It can be in three states:

| State | Meaning |
|---|---|
| Free | The block of memory has no references to it and is available for allocation |
| Reserved | The block of memory is available for your use and cannot be used for any other allocation request. However, you cannot store data to this memory block until it is committed |
| Committed | The block of memory is assigned to physical storage |

To reserve memory the GC calls the `VirtualAlloc` function, and releases it by calling `VirtualFree`.

**Managed heap**
- When you initialize a new process, the runtime reserves a contiguous region of address space for it. This reserved address space is called the managed heap.
- The managed heap maintains a pointer to the address where the next object will be allocated; initially set to the heap's base address. When an application creates the first reference type, memory is allocated at the base address. When it creates the next object, the GC allocates memory immediately following the first object. As long as address space is available, the GC continues to allocate in this manner (`[ Obj1 ][ Obj2 ][ Obj3 ][ Free Space ]`).
- All reference types are allocated on the managed heap. All threads in the process allocate memory on the same heap.
- Allocating from the managed heap is faster than unmanaged allocation because the runtime allocates by adding a value to a pointer; it's almost as fast as allocating on the stack. Objects allocated together stay together on the heap to preserve locality.
- Heap has 2 types: small object heap and large object heap.

**Stack vs heap**
- Stack variables are stored directly in memory; allocation is done when the program is compiled; access is very fast. A method pushes data onto the stack as it executes.
- Heap variables have memory allocated at run time; slower; requires the overhead of a GC; allows objects to be allocated/deallocated in random order.

**Unmanaged heap / unmanaged resources:** memory not controlled by the GC (pointers, native code, COM objects, file handle, window handle, network connection). The most common type of unmanaged resource is an object that wraps an OS resource such as a file handle, window handle or network connection. .NET apps use `IDisposable` and finalizers to handle them. Unmanaged resources need manual cleanup (`Dispose`, `using`).

### When does GC occur (Garbage collection occurs when)

1. System has low physical memory (determined by the low memory notification from the OS or low memory as indicated by the host).
2. `GC.Collect` method is called.
3. (Original lists two items; threshold of generation 0 is also implied in the generation notes.)

### How GC determines whether objects are live

GC determines objects are no longer being used by examining the application's roots. Roots include static fields, local variables on a thread's stack, CPU registers, GC handles and the finalize queue. Each root either refers to an object on the managed heap or is set to null. Using this list, the GC creates a graph containing all the objects reachable from the roots. Objects not in the graph are unreachable from the application's roots.

Roots, 3 types:
1. Stack roots: stack variables provided by the JIT compiler and stack walker.
2. Garbage collection handles: handles that point to managed objects and can be allocated by user code or by the CLR.
3. Static data: static objects in application domains that could be referencing other objects.

### What happens during a garbage collection (3 phases)

1. **Marking phase:** finds and creates a list of all live objects.
2. **Relocating phase:** updates the references to the objects that will be compacted.
3. **Compacting phase:** reclaims the space occupied by the dead objects and compacts the surviving objects. The reclaiming process compacts live objects so they are moved together and dead space is removed. It also positions the managed heap's pointer after the last reachable object, and the GC makes the necessary pointer corrections so the application's roots point to the objects in their new locations.

The large object heap (LOH) is not compacted, because copying large objects imposes a performance penalty.

### Generations

The managed heap is divided into three generations (0, 1, 2) so it can handle long-lived and short-lived objects separately. The GC performs collection in a specific generation rather than releasing memory for the entire heap each time, because it's faster to compact a portion of the heap than the entire heap, and objects that survive collections tend to have longer lifetimes.

| Generation | Description |
|---|---|
| Gen 0 | Youngest generation, short-lived objects (e.g. local variables). Newly allocated objects form a new generation and are implicitly Gen 0 collections unless they are large objects, in which case they go on the LOH (collected with Gen 2) |
| Gen 1 | Promoted from Gen 0 (mid-lived). Acts as a buffer between short-lived and long-lived objects. Objects that survive a Gen 0 collection are promoted to Gen 1; objects that survive Gen 1 are promoted to Gen 2 |
| Gen 2 | Long-lived objects (e.g. static data, singleton instances). Contains static data. Objects in Gen 2 that survive a collection remain in Gen 2 until determined unreachable in a future collection. Collection is the most expensive |

- Objects on the large object heap (objects of about 85,000 bytes or more, usually arrays; sometimes referred to as generation 3) are also collected in generation 2.
- If a collection of generation 0 does not reclaim enough memory for the application to create a new object, the GC can perform a collection of generation 1, then generation 2. After compacting reachable memory, survivors are promoted to the next generation.
- Generational GC improves performance by focusing on short-lived objects (Gen 0 bucket).

### Finalizers and Dispose (Memory Management part 1/2/3)

Unmanaged resource question: so what about huge resources, how do we release them explicitly/manually? ANSWER: `Dispose` method from the `IDisposable` interface. Release by `Dispose()` or `Finalize()`.

Two ways: 1. using finalizers (destructor); 2. implementing the `Dispose` method from `IDisposable`.

Finalizer notes:
- Final clean-up when a class instance is being collected by the GC.
- A class can have only one finalizer; a finalizer has no modifiers or parameters.
- Finalizers cannot be called explicitly, they are called by the GC.
- Adding the finalizer (destructor) while implementing the dispose pattern becomes a SAFEGUARD to clean up resources if the client does NOT call the Dispose method.
- Why need Dispose()? Why need destructor/finalize when we have Dispose()? (as above)
- Slower; objects with finalizers survive an extra collection (see the Finalizer lifecycle in the other notes).

Dispose pattern (implementation of the Dispose pattern):

```csharp
#region IDisposable Support
private bool disposedValue = false;

public void Dispose()
{
    if (disposedValue == false)
    {
        // This is the first call to Dispose. Necessary clean-up will be done!
        // Unmanaged resources are cleaned up here
        disposedValue = true;
    }
    else
    {
        // Dispose is called more than one time. No need to clean up!
    }
}
#endregion
```

Ways to call Dispose:
1. Dispose method explicitly (explicit call: `Dispose()` called by the user).
2. Call Dispose using the `using` statement.
3. Call Dispose more than once and see the output (second call: no need to clean up).
4. See what happens if we don't call Dispose explicitly: implicit call, `Dispose()` called by finalization.

Original code regions: MEMORY_MANAGEMENT_PART_1 (finalizer demo), PART_2 (call Dispose explicitly / more than once / using), PART_3 (don't call Dispose explicitly). Their output is shown in the notebook as "output".

### Summary (Menory Mangement page)

- Automatic memory management in .NET: the GC reclaims unused objects, frees memory occupied by objects no longer referenced.
- Managed heap = memory region controlled by the GC. Unmanaged heap = memory not controlled by the GC.
- Works in generations (Gen 0, Gen 1, Gen 2) for efficiency ("Bucket Generation").
- Gen 0 -> short-lived (e.g. local variables); Gen 1 -> promoted from Gen 0 (mid-lived); Gen 2 -> long-lived objects (e.g. static fields, singleton instances) and collection is the most expensive.
- Note: unmanaged resources need manual cleanup (`Dispose`, `using`).

# Memory Management: GC, Managed Heap, Finalize vs Dispose, Stack vs Heap

> Source: CSharp.one (pages: .NET Garbage Collection & Managed Heap, Managed Heap, Finalize vs Dispose, Ways to call Dispose, Stack Vs Heap, Memory Management 2.1/2.2, Garbage Collector, Finalizer and Dispose, Dispose()). Dated 04-05 October 2025.

---

## .NET Garbage Collection (GC) & Managed Heap: Interview Notes

### Garbage Collection

- Automatic memory management in .NET.
- Reclaims memory used by objects no longer referenced.
- **Scope limitation:** GC manages only the Managed Heap (reference types).
- Does **not** clean up unmanaged resources (file handles, DB connections, sockets, native memory).
- For unmanaged resources, use `Dispose()` / `using` / implement `IDisposable`.
- GC runs automatically, but can be forced by:
  - `GC.Collect()` (avoid in production)
  - Low memory notification from OS/host.

### Phases of Garbage Collection

1. **Marking Phase**: identify live (reachable) objects.
2. **Relocating Phase**: update references of surviving objects.
3. **Compacting Phase**: remove dead objects, compact live ones.

### GC Generations

| Generation | Holds | Collection |
|---|---|---|
| **Gen 0** | Short-lived objects (e.g. local variables) | Collected most frequently |
| **Gen 1** | Mid-lived objects (survivors from Gen 0) | Promoted from Gen 0 |
| **Gen 2** | Long-lived objects (e.g. static data, singletons) | Collected less frequently; expensive collection. Objects in Gen 2 remain until unreachable; cleaned up only in a Gen 2 collection |
| **LOH** (Large Object Heap) | Objects > 85 KB | Collected during Gen 2 GC. **Not compacted** (or rarely): avoids the high cost of moving large blocks |

**Generational GC advantage:** most objects die young, so GC optimizes by frequently collecting Gen 0.

### Managed Heap

- All reference types are allocated here.
- At process startup, the runtime reserves a contiguous memory region, controlled by the GC.
- **Allocation process:** objects are allocated sequentially, so the heap pointer moves forward. When memory is full, GC runs, reclaims unused memory and compacts the heap.

```
Before GC: [Obj1][Free][Obj2][Free][Obj3]
After GC:  [Obj1][Obj2][Obj3][Free Space]
```

---

## Garbage Collector (detail pages, merged)

### Memory management in .NET

- The managed heap is divided into **three generations: 0, 1 and 2**. The GC collects in a specific generation rather than releasing memory for the entire managed heap each time it performs a collection.
- If a collection of generation 0 does not reclaim enough memory for the application to create a new object, the GC can perform a collection of generation 1, then generation 2.
- **Gen 0**: short-lived. **Gen 1**: promoted object from Gen 0 (mid-lived). **Gen 2**: contains static data or singleton instances; released only during a Gen 2 GC cycle.
- Collection is determined by either the low memory notification from the OS or low memory as indicated by the host.

### Large Object Heap (LOH)

- Objects larger than 85,000 bytes are placed in the LOH.
- The LOH is not compacted, because copying large objects imposes a performance penalty. GC doesn't compact the LOH frequently to avoid performance overhead.

### Allocating from the managed heap

- **First object allocation:** the managed heap pointer starts at the base address and moves forward with each allocation.
- **Process startup:** the runtime reserves a contiguous memory region called the Managed Heap.
- **Next allocations:** new objects are stored immediately after the previous one. Each object is placed sequentially in memory; the heap pointer moves forward as new objects are added.
- As long as address space is available, the GC continues to allocate space for new objects in this manner.
- Allocating from the managed heap is faster than unmanaged allocation: the runtime allocates memory for an object by adding a value to a pointer, so it's almost as fast as allocating from the stack.

### Memory compaction (reallocation)

**Step 1: initial allocation (before GC runs)**

```
[ Obj1 ][ Free Space ][ Obj2 ][ Free Space ][ Obj3 ]
```

When objects are no longer referenced, the GC reclaims memory, causing gaps in the heap.

**Step 2: reallocation (after GC runs)**

- GC identifies unreachable objects; it marks objects that are still in use. Unused (garbage) objects are removed.
- GC may need to compact memory for efficient allocation: surviving objects are moved to eliminate gaps.
- After GC compaction: `[ Obj1 ][ Obj2 ][ Obj3 ][ Free Space ]`. Gaps removed, objects shifted left; the heap pointer is updated (reset) to the next free space.

| Step | Process |
|---|---|
| 1. Allocation | Objects allocated sequentially in Managed Heap |
| 2. Mark Phase | GC marks reachable objects |
| 3. Sweep Phase | GC removes unreachable (garbage) objects |
| 4. Compaction | GC moves remaining objects to remove fragmentation |
| 5. Reallocation | New objects are allocated at the next available space |

### GC.Collect (collection specific)

```csharp
GC.Collect(0); // Only collects Generation 0 objects (short-lived)
GC.Collect(1); // Collects Generation 0 and 1 objects
GC.Collect(2); // Collects all generations (0, 1, 2)
```

- `GC.Collect()` forces garbage collection for all objects in all generations (0, 1 and 2).
- **When to use:** rarely! The GC already optimizes memory collection. It should be avoided unless absolutely necessary because the GC is optimized to run efficiently without manual intervention.

### Unmanaged resources

- The most common type of unmanaged resource is an object that wraps an operating system resource, such as a DB connection, network, or `FileStream`.
- Note: `DbContext`, `FileStream` are managed code, but internally they use unmanaged resources.
- Manual code for an unmanaged resource (not tracked by the GC):

```csharp
private IntPtr unmanagedPointer = Marshal.AllocHGlobal(100); // not tracked by GC
```

---

## Finalize vs Dispose

Both are cleanup mechanisms for unmanaged resources (file handles, DB connections, native pointers). They are 2 different mechanisms used for resource cleanup of unmanaged resources.

*The GC only frees managed memory, not unmanaged resources. Unmanaged resources are outside CLR control (file handles, DB handles, native memory), so GC will not free them; you must release them even if the finalizer is called.*

### Finalizer (Destructor `~ClassName()`)

- Provided by the Object class (`Finalize` method, i.e. the Destructor). It is part of the destructor mechanism.
- Acts as a **safety net**: cleanup code that runs automatically before GC reclaims the object; final clean-up when a class instance is collected by the GC.
- Used for: releasing unmanaged resources when `Dispose()` was not called. Useful only if `Dispose()` isn't called.
- Automatically called by the GC when an object is no longer in use.
- **Cannot be called explicitly**; only the GC invokes it. You cannot explicitly call it, but you can implement it in a class to handle cleanup.
- A finalizer does not have modifiers or parameters. A class can have only one finalizer.
- Runs on a background **Finalizer Thread**, so timing is non-deterministic (you don't know exactly when it will be called) and it may delay the actual cleanup. It executes `~Destructor()` at an unspecified time.
- Objects with finalizers require **2 GC cycles**, slowing down collection. Result: cleanup is delayed compared to non-finalizable objects.
- Managed resources may already be gone, so accessing them is unsafe.
- Can optionally call `GC.SuppressFinalize(this)` to avoid finalizer overhead / prevent the finalizer from running, improving performance.
- It has limitations, so it is minimized and replaced with Dispose.
- Prefer `Dispose()` with `SafeHandle` instead of defining your own finalizer.

### Dispose (`IDisposable`)

- Implementing the `Dispose` method from the `IDisposable` interface gives **deterministic** disposal/cleanup of resources: explicit control by the developer, to manually release resources at a predictable time, or to release unmanaged resources immediately instead of waiting for GC.
- You can clean up managed resources too (objects that implement `IDisposable`).
- Implements the `IDisposable` interface, making the class compatible with the `using` pattern.
- Called manually, or automatically via `using` / DI. Often paired with the `using` statement, which automatically calls `Dispose`.
- Example of what it releases: closing a file stream (`CloseHandle`), releasing a database connection.
- The relation to a wrapper: "So you are just telling the wrapper: 'clean yourself up now.'" You do not directly manipulate unmanaged memory or OS handles yourself.

### Why do we need a finalizer if we have Dispose()?

Adding the finalizer (destructor) during the implementation of the dispose pattern becomes a **safeguard** to clean up the resources if the client does **not** call the Dispose method. As Finalize can't be called directly, the question "what about huge resources, how do we release them explicitly/manually?" is answered by Dispose.

### Comparison

| | Finalizer | Dispose |
|---|---|---|
| Purpose | Safety net | Deterministic cleanup, explicit control by developer |
| Who calls | GC only (cannot call explicitly) | Developer, `using`, DI |
| Timing | Non-deterministic, background Finalizer Thread | Predictable |
| Cost | 2 GC cycles | None extra |

### `disposing` flag

| Call | disposing | Cleans |
|---|---|---|
| Explicit `Dispose()` | `true` | managed + unmanaged |
| GC Finalizer | `false` | unmanaged only |

**Why `disposing = false` only cleans unmanaged:** it indicates the finalizer is being called, and you should only clean up unmanaged resources because managed objects may already have been finalized by the GC.

### GC lifecycle (when an object has a finalizer)

When an object without a finalizer is no longer reachable, the GC detects it and immediately reclaims its memory in a single GC cycle. When an object has a finalizer (`~Destructor`), the process is different:

1. **1st GC cycle:** GC finds the object unreachable (it has no references). Because it has a finalizer, it is moved to the **Finalization Queue** (not deleted yet).
2. **Finalizer thread runs:** executes `~Destructor()`, releasing unmanaged resources. This releases unmanaged resources but does not free memory yet.
3. **2nd GC cycle:** the object is now truly unreachable/finalized, so the GC actually removes it from memory (reclaims the object's memory from the managed heap).

This is the key difference between **releasing unmanaged resources** (done in Finalize) and **freeing memory** (done by the Garbage Collector).

**Why we need 2 GC cycles, example** (assume A is an unmanaged resource and B is a managed resource):

| Step | What happens |
|---|---|
| 1st GC cycle | Object found unreachable -> moved to Finalization Queue (not deleted yet). A and B still in memory. |
| Finalizer thread runs | Calls `~MyClass()` -> releases unmanaged A. |
| 2nd GC cycle | Object is now finalized -> GC actually removes it. B (managed memory) reclaimed. |

If A is freed manually (Dispose), B is still on the heap until GC reclaims it.

### Dispose pattern: example 1 (unmanaged pointer)

```csharp
public class ResourceHolder : IDisposable
{
    private bool disposed = false;
    private IntPtr unmanagedResource; // Assume some unmanaged resource

    public ResourceHolder()
    {
        unmanagedResource = /* allocate some unmanaged resource */;
    }

    // Called by developer
    public void Dispose()
    {
        Dispose(true);             // developer call so you should free both managed and unmanaged resources.
        GC.SuppressFinalize(this); // as developer call, GC should not call again; improves performance
    }

    protected virtual void Dispose(bool disposing)
    {
        // disposing parameter distinguishes between a regular call to Dispose or by finalizer call
        if (disposed) // if already disposed then return
            return;

        if (disposing) // Developer call so release MANAGED RESOURCES
        {
            // Dispose MANAGED RESOURCES if any (not needed in this example)
        }

        // Free unmanaged resources (always)
        if (unmanagedResource != IntPtr.Zero)
        {
            unmanagedResource = IntPtr.Zero;
        }

        disposed = true;
    }

    // Finalizer (safety net, ensuring unmanaged resources are released if Dispose was not called).
    // Override a finalizer only if Dispose(bool disposing) above has code to free unmanaged resources.
    ~ResourceHolder()
    {
        Dispose(false); // called by GC, so only free unmanaged resources, because at that point managed resources may have already been finalized by GC
    }
}
```

### Dispose pattern: example 2 (FileStream, great code)

```csharp
public class ResourceHolder : IDisposable
{
    // Managed resource
    private FileStream fileStream;
    private List<string> data = new List<string>();
    private bool disposed = false;

    public ResourceHolder(string filePath)
    {
        fileStream = new FileStream(filePath, FileMode.OpenOrCreate);
    }

    // Called by developer
    public void Dispose()
    {
        Dispose(true);             // free managed + unmanaged
        GC.SuppressFinalize(this); // prevent finalizer
    }

    protected virtual void Dispose(bool disposing)
    {
        if (disposed) return;

        if (disposing)
        {
            // Free managed resources
            data?.Clear();
            data = null;

            // Free other managed IDisposable resources
            fileStream?.Dispose(); // FileStream implements IDisposable
        }

        // No raw unmanaged fields here; FileStream handles the OS file handle internally
        disposed = true;
    }

    // Finalizer (safety net)
    ~ResourceHolder()
    {
        Dispose(false); // only unmanaged resources, but FileStream handles it internally
    }
}
```

---

## Ways to call Dispose

Ways to call Dispose methods, code of Dispose. "Call Dispose method more than once and see the output."

1. **Call explicitly:** `connection.Dispose();`
2. **In try's `finally` block**
3. **Using statement**

Related notes ("Memory Management 2.2"):
- **DON'T CALL THE DISPOSE METHOD EXPLICITLY** if you use `using`: the using statement handles that automatically.
- Explicit call: "Dispose() call by user" cleans managed + unmanaged. Implicit call: "Dispose() called by finalization" cleans unmanaged only.
- Let's call Dispose more than once and see the output: first call does the necessary clean-up; later calls print "Dispose is called more than one time. No need to clean up!"
- "So adding the finalizer (destructor) during the implementation of the dispose pattern becomes a safeguard to clean up the resources if the client does not call the Dispose method."

```csharp
class DatabaseConnection : IDisposable
{
    private bool disposedValue = false; // To detect redundant calls

    public void Dispose()
    {
        if (disposedValue)
        {
            Console.WriteLine("Dispose is called more than one time. No need to clean up!");
            return;
        }
        Console.WriteLine("This is the first call to Dispose. Necessary clean-up will be done!");

        RemoveUnmanageData(true);
        disposedValue = true;
        GC.SuppressFinalize(this);
    }

    protected virtual void RemoveUnmanageData(bool disposing)
    {
        if (disposing)
        {
            Console.WriteLine("Explicit call: Dispose() call by user."); // clean managed + unmanaged
            // Write your operational code here
        }
        else
        {
            Console.WriteLine("Implicit call: Dispose() called by finalization."); // clean unmanaged only
        }
        Console.WriteLine("Unmanaged resources are cleaned up here.");
    }

    // TODO: override a finalizer only if RemoveUnmanageData(bool disposing) above has code to free unmanaged resources.
    ~DatabaseConnection()
    {
        RemoveUnmanageData(false);
        // TODO: uncomment the following line if the finalizer is overridden above.
        // GC.SuppressFinalize(this);
    }
}

// 1. Call Dispose method explicitly
class Program1
{
    static void main1(string[] args)
    {
        var connection = new DatabaseConnection();
        connection.Dispose(); // IMP
        connection.Dispose(); // second call: "Dispose is called more than one time..."
    }
}

// 2. Call Dispose in try's finally block
class Program2
{
    static void main1(string[] args)
    {
        var connection = new DatabaseConnection();
        try
        {
            // Write your operational code here
        }
        finally
        {
            connection.Dispose();
        }
    }
}

// 3. Call Dispose using the using statement
class Program3
{
    static void main1(string[] args)
    {
        using (var connection = new DatabaseConnection())
        {
            // Write your operational code here
            // NO CALL TO DISPOSE METHOD BECAUSE THE USING STATEMENT HANDLES THAT AUTOMATICALLY.
        }
    }
}

// 4. What happens if we DON'T call Dispose explicitly
class Program4
{
    static void main1(string[] args)
    {
        var connection = new DatabaseConnection();
        //connection.Dispose();
        // The finalizer runs later: "Implicit call: Dispose() called by finalization."
    }
}
```

---

## Stack Vs Heap

### Value vs reference types

- A **value type** holds the data within its own memory location. [bool, byte, char, decimal, double, float, int, long, uint, ulong, ushort, enum, struct]
- A **reference type** contains a pointer to another memory location that holds the real data. [class, interface, delegate, string, object, dynamic, arrays]

### Comparison

| | Stack | Heap |
|---|---|---|
| Location | Inside RAM (stack segment) | Inside RAM (heap segment) |
| Type of data | Value types (primitive types, local vars) | Reference types (objects, arrays, classes) |
| Memory size | Smaller and fixed size | Larger, dynamically sized |
| Access speed | Faster (LIFO access); access to this memory is very fast | Slower (due to pointer dereferencing); requires reference lookup |
| Allocation | Compile-time planning, but actual allocation at run time when the method executes | Allocated at run time; allocated or deallocated in random order |
| Thread-specific | Yes, each thread has its own stack | No, shared across threads |
| Lifetime | Limited to the method's scope; when method completes | Remains until no references exist (GC) |
| Management | Automatically managed | Managed by the Garbage Collector (GC) |

- Variables allocated on the stack are stored directly in memory (RAM, specifically the stack segment). Variables allocated on the heap have their memory allocated at run time.
- `const` values are embedded in metadata (allocation done when the program is compiled).
- The heap requires the overhead of a garbage collector to keep things in order. The heap is divided into generations (0, 1, 2) to optimize GC performance.
- The stack also stores method call context (local variables, return addresses, etc.).

### What happens on the stack

**When a method starts:** the CLR pushes a stack frame for that method (locals, parameters, etc.). The method then pushes data onto the stack as it executes.

**When the method ends:** the CLR pops that frame. Memory is reclaimed automatically in one operation (no GC needed): "the CLR resets the stack to its previous bookmark, popping all the method's memory allocations is one simple operation."

**Heap:** objects are allocated in the managed heap, which is part of RAM. The GC manages heap memory and automatically frees memory of objects no longer referenced. Order is not fixed: objects can be created and destroyed in any order. Fast access: memory allocation is simple and managed by the CLR execution engine.

### Example: where each variable lives

```csharp
public class Demo
{
    public int Id1 { get; set; }
    public int Id2;
    public int Id3 = 10;
    public object obj { get; set; }
    public Student Student { get; set; }

    public void Fun(int a, int b)
    {
        int c = 0;
        // ...
    }
}

// In Main method
const int n = 100;
int m = 0;
Demo demo = new Demo();
```

| Variable | Type | Lives in |
|---|---|---|
| `n` | const int | Stack (embedded in metadata) |
| `m` | int | Stack |
| `demo` | Demo | Stack (reference) and Heap (object) |
| `a`, `b` (in Fun method) | int | Stack |
| `c` (in Fun method) | int | Stack |
| `Id1`, `Id2`, `Id3` | int | Heap (as part of Demo instance) |
| `obj` | object | Heap (reference in Demo object points to heap) |
| `Student` | Student | Heap (reference in Demo object points to heap) |
| `Name` (string in Student) | string | Heap |

# Covariance and Contravariance

> Source: CSharp.one

## Covariance and contra-variance [4.0]

- Allow more flexible assignments for type relationships (like inheritance) when dealing with generics, delegates, and interfaces in C#.
- They describe how type relationships (e.g. inheritance) are preserved or reversed when dealing with generic types, delegates or method parameters.
- They provide flexibility with generic types and delegates, letting you use derived types (covariance) or base types (contravariance) in place of the original types.
- **Covariance preserves assignment compatibility and contra-variance reverses it.**
- You can't directly assign a Base object to a Child variable (type mismatch).
- Where to use: assignment (right-hand side).

| | Covariance (Output) | Contravariance (Input) |
|---|---|---|
| Meaning | Allows a more derived type than originally specified. Use a Child type where a base type is expected (outputs) | Allows a more generic type than originally specified. Use a base type where a child type is expected (inputs) |
| Keyword | `out` | `in` |
| Position | Return types in methods (output-only); values being produced | Parameter types in methods (input-only); values being passed in |
| Example | If Dog is derived from Animal, `IEnumerable<Dog>` can be treated as `IEnumerable<Animal>` | If Dog is a subclass of Animal, `Action<Animal>` can be treated as `Action<Dog>` |
| Works with | `IEnumerable<T>`, `Func<T>`, generics with `out`, delegate return types | `Action<T>`, `IComparer<T>`, generics with `in`, delegate parameter types |

Older notes (to be deleted page):
- Covariance: child can be used instead of parent; "means we can use a more derived type"; use a derived class where a base class is expected.
- Contra-variance allows a less derived type than originally specified; the method is passed a less specific type (parent can pass).
- Covariance: method returns a more specific type.
- Covariance comes into the picture when working with mutable collections. `List<T>` is not covariant because we can add type T or its subtype; covariance is only safe when you are only allowed to read (immutable). (Note in original: "WRONG AHE (no change): immutable collection classes like lists are covariant [need to check]".)
- Contravariance is only for delegates and interfaces, not regular methods or classes.

## Covariance example

```csharp
string[] strings = new[] { "a", "b", "c" };
object[] objects = strings;                         // Covariance: string[] is treated as object[]

IEnumerable<string> strings2 = new List<string> { "a", "b", "c" };
IEnumerable<object> objects2 = strings2;            // Covariance: IEnumerable<string> is treated as IEnumerable<object>

Func<string> getString = () => "Hello";
Func<object> getObject = getString;                 // Covariance: Func<string> is treated as Func<object>
Console.WriteLine(getObject());                     // Prints "Hello"
```

Where `string` is derived from `object`.

### Covariance in delegate return types / generics (`out`)

```csharp
interface IAnimal { }
class Dog : IAnimal { }

interface ICage<out T> where T : IAnimal { }
class Cage<T> : ICage<T> where T : IAnimal { }

ICage<IAnimal> animalCage = new Cage<Dog>();        // Covariance works with 'out'
```

## Contravariance example

```csharp
Action<object> printObject = obj => Console.WriteLine(obj);
Action<string> printString = printObject;           // Contravariance: Action<object> is treated as Action<string>
printString("Hello");                               // Works because string is an object

IComparer<object> objectComparer = Comparer<object>.Default;
IComparer<string> stringComparer = objectComparer;  // Contravariance: IComparer<object> is treated as IComparer<string>
```

### Contravariance in delegate parameters / generics (`in`)

```csharp
interface IFeeder<in T> where T : IAnimal { }
class Feeder<T> : IFeeder<T> where T : IAnimal { }

IFeeder<Dog> dogFeeder = new Feeder<IAnimal>();     // Contravariance works with 'in'
```

Notes:
- The term "contravariance" suggests you can use a Base where a Child is expected, but in practice it is more about method assignments than direct object assignments.
- Contravariance works in delegate assignments but not in direct object assignments.
- Contravariance is **not automatic**: it only works in specific scenarios (delegate parameter types, generic delegates / interfaces with `in`).
- The `in` keyword tells the compiler that the type parameter is input-only (contravariant).
- Parameter types in delegates are contravariant. Contravariance works at the built-in delegate type level (`Action<T>`), not at the method group or custom delegate level.
- Note: contravariance does not work with method groups directly in C#.

## Covariant Return Types in C# 9.0

```csharp
class Animal { }
class Dog : Animal { }

class AnimalFactory
{
    public virtual Animal Create() => new Animal();
}

class DogFactory : AnimalFactory
{
    // Allowed in C# 9.0: return a more specific type
    // Not allowed before 9.0 (C# 8.0): return type must match exactly -> compile-time error
    public override Dog Create() => new Dog();
}

AnimalFactory factory = new DogFactory();
Animal animal = factory.Create();                   // Works!

DogFactory dogFactory = new DogFactory();
Dog dog = dogFactory.Create();                      // More specific type, no casting needed
```

## Covariance (out): producing data

```csharp
interface ICovariant<out T>     // T is only used as output (return type)
{
    T GetItem();
}

class DogProvider : ICovariant<Dog>
{
    public Dog GetItem() => new Dog();
}

ICovariant<Dog> dogProvider = new DogProvider();
ICovariant<Animal> animalProvider = dogProvider;    // Covariance allows this
Animal animal = animalProvider.GetItem();           // Returns a Dog but treated as Animal
```

- Allows a more derived type (Derived) to be assigned to a less derived type (Base).
- Why it works: `ICovariant<Dog>` can be assigned to `ICovariant<Animal>` because Dog is derived from Animal.
- The `out` keyword ensures T is used only in return types (not as method parameters).
- Restriction: T can only be returned, not passed as a method parameter.

## Contravariance (in): consuming data

```csharp
interface IContravariant<in T>  // T is only used as input (method parameters)
{
    void Process(T item);
}

class AnimalProcessor : IContravariant<Animal>
{
    public void Process(Animal item) => Console.WriteLine("Processing an animal.");
}

IContravariant<Animal> animalProcessor = new AnimalProcessor();
IContravariant<Dog> dogProcessor = animalProcessor; // Contravariance allows this
dogProcessor.Process(new Dog());                    // Treats Dog as an Animal
```

- Allows a less derived type (Base) to be assigned to a more derived type (Derived).
- Why it works: `IContravariant<Animal>` can be assigned to `IContravariant<Dog>` because an Animal processor can handle all Dog instances.
- Restriction: T can only be a method parameter, not returned.

## Indexers (smart arrays) (from the "To be deleted" page)

- Allow instances of a class/struct to be indexed just like arrays; class property that lets you access a member variable using the features of an array.
- Created using the `this` keyword.
- Indexers do not have to be indexed by an integer value; it is up to you how to define the specific look-up mechanism.
- Can be overloaded.

```csharp
<modifier> <return type> this[argument list]
{
    get { /* your get block code */ }
    set { /* your set block code */ }
}
```

```csharp
class StringDataStore
{
    private readonly string[] strArr = new string[10]; // internal data storage

    // int type indexer
    public string this[int index]
    {
        get
        {
            if (index < 0 || index >= strArr.Length)
                throw new IndexOutOfRangeException("Index out of range");
            return strArr[index];
        }
        set
        {
            if (index < 0 || index >= strArr.Length)
                throw new IndexOutOfRangeException("Index out of range");
            strArr[index] = value;
        }
    }

    // string type indexer
    public string this[string name]
    {
        get
        {
            foreach (string str in strArr)
            {
                if (str != null && str.ToLower() == name.ToLower())
                    return str;
            }
            return null;
        }
        set => strArr[0] = value;   // as noted in the original
    }
}

class Program12
{
    static void Main()
    {
        StringDataStore strStore = new StringDataStore { [0] = "One", [1] = "Two", [2] = "Three", [3] = "Four" };
        Console.WriteLine(strStore["one"]);
        Console.WriteLine(strStore["two"]);
        Console.WriteLine(strStore["Three"]);
        Console.WriteLine(strStore["Four"]);
        strStore["one"] = "A";      // because on string indexer "set"
    }
}
```

Variance demo class from the same page:

```csharp
public class Co
{
    public Co()
    {
        // Covariance.
        // An object that is instantiated with a more derived type argument
        // is assigned to an object instantiated with a less derived type argument.
        // Assignment compatibility is preserved.
        IEnumerable<string> strings = new List<string>();
        IEnumerable<object> objects = strings;

        // Contra-variance.
        //IEnumerable<string> strings2 = objects2;   // does not compile
        IEnumerable<object> objects2 = new List<object>();
    }
}
```

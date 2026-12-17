---
name: csharp-15
description: Write, review and modernize C# 15 (.NET 11) code correctly. Covers every C# 15 feature - collection expression arguments (`[with(...), ...]`), union types (`union`, `[Union]`, `IUnion`, custom unions), closed class hierarchies (`closed`), extension indexers, labeled `break`/`continue`, and notes on the out-of-scope non-virtual static interface members and preview memory-safety model. Use when code targets net11.0 or LangVersion 15, when the user mentions any of these features, when replacing marker interfaces, `goto`/flag loop exits or capacity/comparer boilerplate, or when the build reports CS8121, CS8509, CS8655, CS8510, CS0121/CS0411 on a `with(...)` element, CS9370 or CS9380.
---

# C# 15

C# 15 ships with the .NET 11 SDK and Visual Studio 2026. It is the default language version for
projects that target `net11.0`. Its features are:

| Feature | Keyword / syntax | Needs preview? |
| --- | --- | --- |
| Collection expression arguments | `[with(args), e1, e2]` | No |
| Union types | `union U(A, B);`, `[Union]` | No |
| Closed hierarchies | `closed class` / `closed record class` | No |
| Extension indexers | `this[...]` inside `extension(T x) { }` | No |
| Labeled `break` / `continue` | `outer: for (...) { ... break outer; }` | No |
| Non-virtual static interface members on older runtimes | `static` helpers in interfaces on .NET Framework / netstandard | No |
| Memory safety model | `unsafe(expr)`, `safe`, requires-unsafe `unsafe` members | **Yes** (`LangVersion=preview` + feature flag) |

Read "This setup" and section 0 first, then the section for the feature you are using. Each
section ends with the mistakes to avoid.

---

## This setup

The rules below win over the generic samples in the rest of this skill. They assume the
dotnet-guardrails setup: its `.editorconfig`, analyzers and `CLAUDE.md` rules.

- **Adapt every sample to `.editorconfig` before using it.** The samples use `var`, one-line `if`s
  without braces, several statements per line and bare `default!`. Here:
  - `var` is an error: write explicit types.
  - StyleCop requires braces on every `if`/loop body, one statement per line, and lines of at most
    100 chars. Private fields are `_camelCase`.
  - Every null-forgiving `!` needs a `// !` justification comment above the statement
    (`Nullable.Extended.Analyzer`, see `CLAUDE.md`).
- **Failures keep going through the project's `Result` type.** When the project has one, a union
  doesn't replace it: don't write your own union `Result`/`Ok`/`Error`/`Option` type, and don't
  wrap a `Result` in a union. A union is for a value that is one of several *successful* shapes,
  or for the set of errors a `Result` can carry when the `Result` type is built for that.
  [Hlibz.Results](https://github.com/hlib-zinchenko/Hlibz.Results) is: `Result<T, TError>` takes a
  union of error records as `TError`, declared beside the method that returns it, such as
  `public union TakeOrderError(OrderNotFound, InvalidStatusTransition);`.
- **Check `Hlibz.TypeRules.Analyzers` first.** Before you put `closed` or `union` on entities,
  endpoints, handlers, requests, error records, EF configurations or similar types, check that
  the `typerules.*` rules in `.editorconfig` accept the shape. TypeRules 1.0.0 predates C# 15: a
  `closed` class is implicitly `abstract` and can't be `sealed`, and a `union` lowers to a struct,
  which can clash with "`internal sealed`" rules.
- **No extension indexers in EF Core queries.** `Select`/`Where` lambdas over an `IQueryable` are
  expression trees, and extension indexers can't appear in them.
- **Good fits:**
  - `[with(capacity: n), ..]` where calculators or mappers presize lists.
  - `[with(StringComparer.OrdinalIgnoreCase), ..]` for sets.
  - Labeled `break`/`continue` instead of "found" flags in nested loops.
- **No memory-safety preview.** The setup sets no `LangVersion`. Don't enable the preview
  language version or the `updated-memory-safety-rules` feature unless the user asks for it.

---

## 0. Before using any C# 15 feature

1. **Check the language version.** Look at the project's `TargetFramework` and `LangVersion`.
   `net11.0` without a `LangVersion` gives C# 15. To see the active version, temporarily add
   `#error version`: the compiler reports CS8304 with the compiler and language versions.
2. **Don't set `<LangVersion>latest</LangVersion>`.** Microsoft warns against it because it varies
   by machine. Using a language version newer than the target framework's default is unsupported.
   Prefer moving the TFM to `net11.0`.
3. **Union types need runtime types.** `System.Runtime.CompilerServices.UnionAttribute` and
   `System.Runtime.CompilerServices.IUnion` ship in the .NET 11 runtime. The compiler does **not**
   synthesize them. When you target an older TFM, the project must reference or define them.
4. **Know the new contextual keywords.** These can break existing identifiers, and `@` escapes them
   (details in section 8):
   - `with(` at the start of a collection-expression element: use `@with(...)` to call a method
     named `with`.
   - `union` before a type name in a declaration: use `@union`.
   - `closed` in type declarations and modifier positions: use `@closed`.
   - `safe`, in preview, as a member modifier: use `@safe`.
5. **Verify against the shipped Learn reference.** C# 15 shipped with .NET 11 GA (SDK 11.0.100,
   2026-11-10). The `proposals/csharp-15.0` feature specs may still differ from the shipped
   compiler. The Microsoft Learn language reference (see Sources) describes shipped behavior, so
   check it when something here looks off, and it wins when they disagree. This skill was checked
   against the GA "What's new in C# 15" page and the .NET 11 compiler breaking-changes list on
   2026-11-13.

---

## 1. Collection expression arguments: `with(...)`

Pass arguments to the target collection's constructor or builder method from inside a collection
expression. The `with(...)` element must be the **first** element.

```csharp
string[] values = ["one", "two", "three"];

List<string> names = [with(capacity: values.Length * 2), .. values];          // List<T>(int capacity)
HashSet<string> set = [with(StringComparer.OrdinalIgnoreCase), "Hello", "HELLO", "hello"]; // 1 element
IList<int> numbers = [with(capacity: 100), 1, 2, 3];                           // creates List<int>(100)
List<int> copy = [with([1, 2]), 3];                                            // List<T>(IEnumerable<T>): 1, 2, 3
```

### How `with(...)` binds, by target type

| Target type | What `with(args)` does |
| --- | --- |
| Class/struct implementing `IEnumerable` (no `[CollectionBuilder]`, not a type parameter) | Overload resolution over accessible instance constructors. Named arguments and `params` (expanded form) work. |
| Type with `[CollectionBuilder(typeof(B), "Create")]` | Overload resolution over `Create` overloads, treating each as if its last parameter were removed. `args` go **before** the final `ReadOnlySpan<T>` parameter, which is always last. |
| `IEnumerable<T>`, `IReadOnlyCollection<T>`, `IReadOnlyList<T>` | Only `with()` (empty) is allowed. It means the same as no `with`. |
| `ICollection<T>`, `IList<T>` | `with()` or `with(int capacity)`. The compiler constructs a `List<T>`. |
| Arrays, `Span<T>`, `ReadOnlySpan<T>`, anything else | **Error**, even for an empty `with()`. |

### Builder types can take configuration parameters

C# 15 lets `Create` methods take extra parameters before the span. A type can have several `Create`
overloads.

```csharp
[CollectionBuilder(typeof(MySetBuilder), nameof(MySetBuilder.Create))]
public sealed class MySet<T> : IEnumerable<T>
{
    private readonly HashSet<T> _items;

    internal MySet(ReadOnlySpan<T> items, IEqualityComparer<T>? comparer = null)
    {
        _items = new HashSet<T>(comparer);
        foreach (var item in items) _items.Add(item);
    }

    public IEnumerator<T> GetEnumerator() => _items.GetEnumerator();
    IEnumerator IEnumerable.GetEnumerator() => GetEnumerator();
}

public static class MySetBuilder
{
    public static MySet<T> Create<T>(ReadOnlySpan<T> items) => new(items);
    public static MySet<T> Create<T>(IEqualityComparer<T> comparer, ReadOnlySpan<T> items) => new(items, comparer);
}

MySet<string> s = [with(StringComparer.OrdinalIgnoreCase), "A", "a", "B"]; // two elements
MySet<string> t = [with(), "x"];                                          // calls Create(ReadOnlySpan<T>)
```

When you author a builder, put the element span **last** and the configuration parameters first.
Don't make the span the first parameter with optional parameters after it, because `with(...)`
can't bind to that shape.

### Types that require constructor arguments now work

Before C# 15, a collection-expression target needed a parameterless constructor. Now a type whose
constructors all take arguments is a valid target, but only when the expression has a `with(...)`:

```csharp
public class NamedValues(string name) : List<int>
{
    public string Name { get; } = name;
}

NamedValues readings = [with("temperature"), 18, 21, 24];
// NamedValues bad = [18, 21, 24];   // error: no parameterless constructor and no with(...)
```

### Evaluation order

The `with(...)` arguments are evaluated first, then the elements, left to right, each exactly once.
For `.. GetItems()`, `GetItems()` is *called* in its left-to-right position, but *enumerating* its
result may happen after later elements are evaluated. Don't rely on enumeration side effects being
ordered relative to later elements.

### Overload resolution and inference ignore the arguments

Only the *presence* of `with(...)` affects whether a collection expression converts to a candidate
type. The arguments themselves don't. They take part in resolution only after the target type is
fixed.

```csharp
static void Print(List<string> values) { }
static void Print(HashSet<string> values) { }

Print([with(StringComparer.OrdinalIgnoreCase), "one", "ONE"]); // CS0121: ambiguous
HashSet<string> h = [with(StringComparer.OrdinalIgnoreCase), "one", "ONE"];
Print(h);                                                        // OK

static void Use<T>(List<T> values) { }
Use([with(10)]);        // CS0411: T can't be inferred from a capacity argument
Use<int>([with(10)]);   // OK
```

### Mistakes to avoid

- Don't put `with(...)` anywhere but first. That's a compile error.
- Don't pass `dynamic` arguments; that's an error. `__arglist` isn't supported either.
- Don't use `with` on arrays or spans. Choose `List<T>`, `HashSet<T>` or a builder type instead.
- `[with(default)]` on `List<int>` is ambiguous between constructors. Use named arguments
  (`with(capacity: n)`) for clarity.
- `IReadOnlyList<T> x = [with(capacity: 10)]` is an error because read-only interfaces accept only
  `with()`. Target `List<T>` when you want to set the capacity.
- Dictionary-interface targets (`IDictionary<K,V>`, `IReadOnlyDictionary<K,V>` with comparer
  arguments) appear in the spec, but they belong to the separate *dictionary expressions* proposal,
  which **didn't ship** in C# 15: it's absent from the GA feature list and the Learn reference, and
  Roslyn still lists it as in progress. Don't use dictionary expressions or `key: value` elements.
- `with(...)` is a collection-expression feature. Classic initializers
  (`new List<T>(capacity) { ... }`) are unchanged.
- **Good refactors:** `new List<T>(n)` followed by `AddRange`, and `new HashSet<T>(comparer) { ... }`,
  become `[with(n), .. src]` and `[with(comparer), a, b]`.

---

## 2. Union types

A union value is exactly one of a fixed set of **case types**. The compiler provides implicit
conversions from each case type, exhaustive `switch` checking and null-state tracking. C# unions
are unions of *types*, not tagged unions. For a discriminated union, declare fresh record types as
the cases.

```csharp
public record class Cat(string Name);
public record class Dog(string Name, string Breed);
public record class Bird(string Name);

public union Pet(Cat, Dog, Bird);

Pet pet = new Dog("Rex", "Labrador");   // implicit union conversion

string name = pet switch
{
    Dog d => d.Name,
    Cat c => c.Name,
    Bird b => b.Name,
};                                      // exhaustive: no `_` arm needed
```

### When to use a union

- **Message or command dispatch over a closed set**, where adding a case should produce warnings at
  every `switch` that doesn't handle it yet.
- **Replacing marker interfaces or abstract base classes** that exist only to group types for
  pattern matching. A union needs no inheritance and no shared members.
- **Combining types you don't own**, such as `union IntOrString(int, string)`. Inheritance can't
  express that.

Use a **closed hierarchy** (section 3) instead when the cases are your own classes, share members
or state, or need reference semantics through a common base class.

### Declaration syntax and rules

```
[attributes] [modifiers] [partial] union Name[<T...>](CaseType1, CaseType2, ...) [: interfaces] [where ...]
    { members }   or   ;
```

- **Case types** can be any type convertible to `object`: classes, structs, interfaces, type
  parameters, nullable types and other unions. Cases may overlap.
- **Lowering.** A union declaration lowers to a plain `struct` (not a `record struct`). The struct
  has `[Union]`, implements `IUnion`, has a `public object? Value { get; }` and one public
  constructor per case type. Value-type cases are **boxed** into the single `object?` field.
- **No record behavior.** A union adds no equality members, cloning or deconstruction. It answers
  "which case is it?", not "what fields does it have?"
- **Body restrictions.** The body may declare methods, computed properties, operators and
  interfaces, but **not** instance fields, auto-properties or field-like events. It also can't
  declare a public single-parameter constructor, because those are the generated case
  constructors. Any constructor you write must chain through `this(...)`, directly or indirectly,
  to a generated one. A member that conflicts with a generated member is an error.
- `union` is contextual. Escape an identifier with `@union`.

```csharp
public record class Meters(double Value);
public record class Feet(double Value);

public union Length(Meters, Feet)
{
    // Inside the body, `this switch` uses union matching on the contents.
    public double TotalMeters => this switch
    {
        Meters m => m.Value,
        Feet f => f.Value * 0.3048,
        _ => throw new InvalidOperationException("The Length has no value."),
    };

    public Length Add(Length other) => new Meters(TotalMeters + other.TotalMeters);
}

// Generic unions and "discriminated" style with fresh case types.
// Syntax only: return failures through the project's Result type, never a union like the
// Result<T> below (see "This setup").
public sealed record class None;
public sealed record class Some<T>(T Value);
public union Option<T>(None, Some<T>);

public sealed record class Ok<T>(T Value);
public sealed record class Error(string Message);
public union Result<T>(Ok<T>, Error);

static Result<int> Parse(string text)
{
    if (int.TryParse(text, out var number))
        return new Ok<int>(number);   // union conversion Ok<int> -> Result<int>
    return new Error($"'{text}' is not a number");
}
```

### Conversions

- An implicit union conversion exists from `E` to union `U` when `E` has a *standard* implicit
  conversion to some case type `C`. It runs the matching creation member, for example
  `new Pet(dog)`. When `U` is a struct, `E` also converts to `U?`.
- If more than one case type is equally applicable, the conversion is **ambiguous** (an error).
- **A user-defined `implicit operator` beats the union conversion.** A user-defined `explicit`
  operator wins only when you write a cast. Without a cast, the union conversion is used.
- A union conversion isn't a standard conversion, so it doesn't chain with a user-defined
  conversion or another union conversion.
- There are **no explicit union conversions** and **no lifted ones**. If `int` is a case type,
  `int?` doesn't convert to the union. Make `int?` the case type if you need that.

### Pattern matching: what each pattern tests

On a union value, type-based patterns look **inside** the union. Untyped recursive patterns look at
the **union instance**.

| Pattern on a union expression | Tests |
| --- | --- |
| Type or declaration pattern: `Dog`, `Dog d` | The **contents** (`Value`) |
| Typed property/positional pattern: `Dog { Breed: "Lab" }` | The contents' type, then the nested patterns on that case value |
| Untyped property/positional pattern: `{ Name: "Rex" }` | The **union instance's** own members or `Deconstruct` |
| List pattern `[...]` | The **union instance's** count and indexer, not the contents' |
| `var x` / `_` | Captures or matches the **union instance** without unwrapping |
| Constant/relational pattern, including `null` | The contents. `null` also matches a null class-union reference or an empty `Nullable<U>`. |

```csharp
public union Pet(Cat, Dog)
{
    public string Name => this switch { Cat c => c.Name, Dog d => d.Name, null => "" };
}

Pet pet = new Cat("Rex");
pet is Dog { Breed: "Labrador" };  // false: tests the contents
pet is { Name: "Rex" };            // true: uses the union's own Name property
pet is not null;                   // true: the contents are non-null (the "has a value" test)

Pet empty = default;
empty is { };                      // TRUE: a non-nullable struct union instance always matches { }
empty is not null;                 // false: the contents are null
```

- `pet is Pet` is **error CS8121**, because `Pet` isn't one of its own case types. A type pattern
  must be compatible with at least one case type. To test for contents, use `is not null` or
  `.Value is not null`. To capture the union, use `var`.
- `x is T` (the is-type operator) behaves as a type pattern on unions.
- Logical patterns keep these distinctions. `var p and not null` captures the union and checks for
  contents. In `Dog and { Breed: "Lab" }`, the type pattern passes the unwrapped `Dog` to the
  property pattern.
- **Avoid recursive unions** such as `union Pet(Cat, Dog, Pet)`. There, `pet is Pet` tests for a
  *contained* `Pet`, which is easy to misread.
- A type parameter constrained to a union type is **never** treated as a union. `u is int` on
  `T u where T : MyUnion` is ordinary type matching.
- Switch on the union itself (`u switch`, or `this switch` inside the body) to get union
  exhaustiveness. Whether patterns over `.Value` (an `object?`) use the case-type knowledge is
  still an open question in the spec, so don't rely on it.

### Exhaustiveness and null: the subtle part

- A `switch` *expression* that handles every case type is exhaustive, with no `_` arm needed, as
  long as nullability analysis considers the contents non-null.
- **Prefer a `null` arm over `_` or `var` arms.** A `_` arm silently swallows a newly added case
  type. A `null` arm keeps the missing-case warning (CS8509) working.
- If any case type is nullable, for example `union NullablePet(Cat?, Dog, Bird)`, the default null
  state of `Value` is "maybe null". Omitting a `null` arm then gives **CS8655**.
- **Trap:** `default(Pet)` holds **null** contents. This happens for default-initialized fields,
  array elements and `default` itself. Yet when all case types are non-nullable, the compiler
  tracks `Value` as "not null" and doesn't warn about a missing `null` arm, so the switch throws
  `SwitchExpressionException` at run time. **Add a `null` arm whenever default union values can
  reach the switch.**
- Null-state rules:
  - The default state of `Value` is "maybe null" if any case type is maybe-null, and "not null"
    otherwise.
  - Creating a union from a value copies that value's null state.
  - A `true` result from `HasValue` or `TryGetValue` makes `Value` "not null" on that branch.

```csharp
static string Describe(Pet? pet) => pet switch   // a nullable union struct works too
{
    Dog d => d.Name,
    Cat c => c.Name,
    Bird b => b.Name,
    null => "no pet",   // matches both an empty Pet? and a Pet whose Value is null
};
```

### Custom (hand-written) union types

Write a union by hand when you need to:

- adapt an existing type,
- use a different storage strategy, such as no boxing or a tagged layout,
- make a class-based union with reference semantics, or
- control the layout for interop.

**The basic union pattern** (all members public):

1. The type has `[System.Runtime.CompilerServices.Union]`.
2. It has one or more public constructors with exactly **one by-value or `in` parameter**. Each
   parameter type defines a case type.
3. It has a public `Value` property of type `object?` (or `object`) with a `get` accessor.

Implementing `IUnion` (`object? Value { get; }`) is recommended. The generated unions implement it,
and it allows runtime checks like `x is IUnion { Value: null }`.

```csharp
[System.Runtime.CompilerServices.Union]
public struct Shape : System.Runtime.CompilerServices.IUnion
{
    private readonly object? _value;
    public Shape(Circle value) { _value = value; }
    public Shape(Rectangle value) { _value = value; }
    public object? Value => _value;
}
```

**Non-boxing access pattern (optional, for performance).** Add `public bool HasValue { get; }` and
one `public bool TryGetValue(out C value)` per case type. With these, the compiler calls
`TryGetValue` for type patterns and `HasValue` for `null` patterns instead of boxing through
`Value`. Each member is independently optional, and neither is a fallback for the other. When a
case type is a nullable value type such as `int?`, the `out` parameter is the underlying `int`. The
compiler only picks a `TryGetValue` through identity, implicit reference or boxing conversions.

```csharp
[System.Runtime.CompilerServices.Union]
public struct IntOrBool : System.Runtime.CompilerServices.IUnion
{
    private readonly int _int; private readonly bool _bool; private readonly byte _tag; // 0 none, 1 int, 2 bool
    public IntOrBool(int? value) { if (value.HasValue) { _int = value.Value; _tag = 1; } }
    public IntOrBool(bool? value) { if (value.HasValue) { _bool = value.Value; _tag = 2; } }
    public object? Value => _tag switch { 1 => _int, 2 => _bool, _ => null };
    public bool HasValue => _tag != 0;
    public bool TryGetValue(out int value) { value = _int; return _tag == 1; }
    public bool TryGetValue(out bool value) { value = _bool; return _tag == 2; }
}

string s = new IntOrBool((int?)42) switch { int i => $"int: {i}", bool b => $"bool: {b}" }; // no boxing
```

**Union member provider.** Use a provider when the constructors must be private, when creation
needs a factory, or when the type is a `record class`, a case the docs call out. Nest a **public**
interface named `IUnionMembers` in the union type and implement it. The compiler then looks for
union members **only** on that interface (inherited members included), never on the type itself.
The interface declares:

- a static `Create(C value)` method per case type, whose return type is identity-convertible to the
  union,
- `Value`,
- optionally `TryGetValue` and `HasValue`.

```csharp
[System.Runtime.CompilerServices.Union]
public struct Outcome<T> : Outcome<T>.IUnionMembers
{
    private readonly object? _value;
    private Outcome(object? value) => _value = value;

    public interface IUnionMembers
    {
        static Outcome<T> Create(T? value) => new(value);
        static Outcome<T> Create(Exception? value) => new(value);
        object? Value { get; }
        bool TryGetValue(out T value);
        bool TryGetValue(out Exception value);
    }

    object? IUnionMembers.Value => _value;
    public bool TryGetValue(out T value) { if (_value is T t) { value = t; return true; } value = default!; return false; }
    public bool TryGetValue(out Exception value) { if (_value is Exception e) { value = e; return true; } value = default!; return false; }
}
```

**Class-based unions** work the same way: put `[Union]` on a class. There, `null` matches both a
null reference and a null `Value`. Seal class-based unions. Per the spec discussion, a derived
class picks up `IUnion` but gets its own constructor set, which produces confusing union matching.

**Well-formedness contract.** The compiler trusts these rules without checking them, so a type
that breaks them gets wrong matching behavior:

- **Soundness:** `Value` is always null or an instance of a case type, even for `default`.
- **Stability:** a union created from case `C` reports `C`, or null if the input was null.
- **Creation equivalence:** if a value converts to two case types, both constructors behave the
  same for it.
- **Consistency:** `HasValue` and `TryGetValue` agree with `Value`.

### Mistakes to avoid

- Don't add instance fields or auto-properties to a `union` body. Put data in the case types.
- Don't use `_ => ...` to "be safe". Use `null => ...` so that new cases still warn.
- Don't assume generated unions are allocation-free: value-type cases box. On hot paths, hand-write
  a union with the non-boxing pattern.
- Don't write `x is MyUnion` to test whether a union holds something. Use `is not null`.
- Don't confuse `{ }` with "has a value". On a struct union, `{ }` always matches.
- Don't nest unions or list a union as its own case unless you're sure you need it.
- Union struct functions that read `this` more than once can see torn updates when a variable is
  reassigned concurrently. If that matters, copy `this` into a local first.

---

## 3. Closed hierarchies: `closed`

`closed` on a class means only its **declaring assembly (and module)** may declare **direct**
subclasses. Because the set of direct descendants is fixed, a `switch` expression that handles them
all is exhaustive without a default arm, including in consuming assemblies.

```csharp
// Assembly 1
public closed record class JobStatus;
public record class Queued : JobStatus;
public record class Running(int PercentComplete) : JobStatus;
public record class Completed(TimeSpan Elapsed) : JobStatus;
public sealed record class Failed(string Error) : JobStatus;

// Any assembly
public static string Describe(JobStatus status) => status switch
{
    Queued => "waiting to start",
    Running(var percent) => $"{percent}% complete",
    Completed(var elapsed) => $"finished in {elapsed.TotalSeconds:F1}s",
    Failed(var error) => $"failed: {error}",
};  // no CS8509

// Assembly 2
public record class Paused : JobStatus;   // error: 'JobStatus' is a closed class
```

### Declaration rules

- `closed` applies **only to classes**, including record classes, not to structs or interfaces.
- A closed class is **implicitly `abstract`**, so you can't instantiate it. Combining `closed` with
  `sealed`, `static` or an explicit `abstract` is an error.
- Direct subtypes must be declared in the same assembly **and module** as the closed class.
- **It isn't transitive.** A plain subclass of a closed class can be extended from other
  assemblies. Mark the leaves `sealed`, or the intermediate levels `closed`, to lock them down.
- **Generic rule:** a generic class that directly derives from a closed class must use **every**
  one of its type parameters in the base class specification.

```csharp
public closed record class Tree<T>;
public record class Leaf<T>(T Value) : Tree<T>;                        // OK
public record class Branch<T>(Tree<T> Left, Tree<T> Right) : Tree<T>;  // OK
public record class Constant<U>(U Value) : Tree<int>;                  // error: U not used in the base
```

- `closed` is contextual. A type named `closed` now needs `@closed` (CS9380), and a field of type
  `closed` may now parse as a modifier (CS1519).

### Exhaustiveness rules

- **Only direct descendants count.** Indirect descendants are covered by their parent's arm.
  Ordinary subsumption still applies: put a more-derived arm (`Sedan`) **before** its base (`Car`).
  The reverse order gives CS8510 (unreachable).
- An arm for the closed base type after all direct descendants is an **unreachable-case error**.
- **Accessibility matters.** If a direct descendant isn't accessible at the switch site (for
  example, an `internal` subtype seen from another assembly, or a `protected` nested subtype), the
  switch isn't exhaustive (CS8509). Fix this with a `_` arm, a base-type arm, or by making every
  direct subtype at least as accessible as the base.
- **Nullable input:** a switch over `JobStatus?` also needs a `null` arm.
- **Type parameters:** a switch over `X` where `X : JobStatus` is exhaustive on the same terms as a
  switch over `JobStatus`.
- **Generic closed bases:** only subtypes that can actually produce the given construction are
  required. For `C<string>`, a `D2<V> : C<V[]>` case isn't needed. Constraints on subtypes
  **aren't** used to rule cases out, and a non-speakable generic subtype makes the switch
  non-exhaustive. Add a base-type arm in those situations.
- A closed class with **no** subtypes isn't exhausted by an empty switch.
- Exhaustiveness applies to `switch` *expressions*, which is where the missing-case diagnostic
  comes from.

### Other effects

- **Sealed hierarchy interface checks.** When every class in a closed hierarchy is `sealed` or
  `closed`, an explicit cast to an interface that no class in the hierarchy implements is a compile
  error, the same rule as for a sealed class.
- **Metadata.** The class gets `[IsClosedType]`, and every constructor gets
  `[CompilerFeatureRequired("ClosedClasses")]`. Older compilers and VB therefore can't derive from
  it.
- **Versioning.** Adding `closed` to a published class, or adding a new direct subtype to a closed
  class, is a **breaking change** for consumers, whose exhaustive switches stop being exhaustive.
  Treat the subtype list as public API.

### Union or closed hierarchy?

| Choose a union when | Choose a closed hierarchy when |
| --- | --- |
| The cases are existing or unrelated types (`int`, `string`, third-party types) | You own every case type and they form one family |
| You don't want inheritance or shared members | The cases share base members, state or virtual behavior |
| A lightweight struct wrapper suits you (watch boxing) | You want reference semantics and polymorphism |
| The same type might belong to several unions | A type belongs to exactly one family |

---

## 4. Extension indexers

C# 14 extension blocks can now declare **indexers**. Indexers are instance members, so the block
needs a **named receiver**.

```csharp
public static class SequenceIndexer
{
    extension(IEnumerable<int> sequence)
    {
        public int this[int index] => sequence.ElementAt(index);
    }
}

IEnumerable<int> numbers = Enumerable.Range(1, 10);
int third = numbers[2];

public static class SettingsExtensions
{
    extension(IDictionary<string, string> settings)
    {
        public string this[string section, string key]          // get + set
        {
            get => settings[$"{section}:{key}"];
            set => settings[$"{section}:{key}"] = value;
        }
    }
}
settings["Logging", "Level"] = "Debug";
```

### Rules

- Extension indexers support everything ordinary indexers do: `get` and `set`, expression bodies,
  `ref`-returning accessors, `scoped` parameters, attributes and `params`.
- **Not allowed:** `abstract`, `virtual`, `override`, `new`, `sealed`, `partial`, `protected` and
  related modifiers, and `init` accessors. These are the existing extension-member restrictions.
- Every type parameter of a generic extension block must appear in the receiver or the indexer's
  parameters.
- `[IndexerName("X")]` changes the metadata names: an `X` property and `get_X`/`set_X`
  implementation methods, `Item` by default. The implementation methods are static methods on the
  enclosing class with the receiver first, so you can disambiguate with
  `SettingsExtensions.get_Item(settings, "Logging", "Level")`.
- **Lookup order** (the first applicable tier wins):
  1. real instance indexers,
  2. implicit `Index`/`Range` support from instance members,
  3. extension indexers,
  4. implicit `Index`/`Range` support from extension members.

  An extension can never hijack an existing instance indexer.
- Within each scope, lookup tries `Length` before `Count`, starting with instance members and then
  moving outward through extension scopes.
- **Type inference** uses only the receiver and the index arguments, never the assigned value.
  `i[42, null] = new object();` fails inference where calling `E.set_Item(...)` would succeed.
- Null-conditional element access (`x?[i]`), index assignments in object initializers, list patterns
  and spread patterns all use the same resolution.

### Unlock `^`, ranges and list patterns with extensions

An extension `Count` or `Length`, an extension `this[int]` and a `Slice(int, int)` make a type
indexable from the end, sliceable and matchable with list patterns. Classic `this`-parameter
extension methods count too.

```csharp
public sealed class Readings(int[] values) { public int[] Values { get; } = values; }

public static class ReadingExtensions
{
    extension(Readings readings)
    {
        public int Count => readings.Values.Length;
        public int this[int index] => readings.Values[index];
        public Readings Slice(int start, int length) => new(readings.Values.AsSpan(start, length).ToArray());
    }
}

Readings r = new([10, 20, 30, 40]);
_ = r[^1];               // 40
_ = r[1..3][0];          // 20
_ = r is [10, .., 40];   // true
```

### Limitations

- Extension indexers are **never used for arrays or `string`**, even if you declare one.
- They can't appear in **expression trees**. This matters for LINQ providers such as EF Core:
  don't use extension indexers inside `IQueryable` lambdas.
- They aren't considered on `base[...]` access, or when the receiver is a type rather than a value.
- Extension `Length` and `Count` don't feed the collection-expression spread optimization, so
  `[.. x]` won't presize from them.

---

## 5. Labeled `break` and `continue`

Put a label directly on a loop or `switch` statement, then name it from an inner statement.

```csharp
outer: for (int row = 0; row < grid.Height; row++)
{
    for (int column = 0; column < grid.Width; column++)
    {
        if (grid[row, column].IsBlocked) continue outer;   // next row
        if (grid[row, column].IsGoal)    break outer;      // leave both loops
    }
}

dispatch: switch (command.Kind)
{
    case CommandKind.Batch:
        foreach (var step in command.Steps)
        {
            if (step.IsAbort) break dispatch;   // exits the switch statement, not just the foreach
            Run(step);
        }
        break;
    default:
        Run(command);
        break;
}
```

### Rules

- `break label;` targets the nearest enclosing `for`, `foreach`, `while`, `do` or `switch`
  **statement** with that label. A `switch` *expression* isn't a target.
- `continue label;` targets only a **loop**. It can't target a `switch`.
- Only the statement **immediately** after the label is labeled. In `a: b: while (...)`, the loop is
  labeled `b`, so `break a;` doesn't target it. Use one label per loop.
- Unlabeled `break` and `continue` behave exactly as before.
- Neither form can leave a `finally` block. If the jump crosses `try` blocks, their `finally`
  blocks run in order, innermost first.
- As with unlabeled jumps, the target must enclose the statement **in the same function**. You
  can't jump out of a lambda or local function to an outer loop.
- Labels share `goto`'s label rules. A label's scope is its whole block, including nested blocks,
  and two labels with the same name and overlapping scopes are an error. **Give each labeled loop
  in a method a distinct name**, such as `rows:` and `cols:`, rather than reusing `outer:`.
- The same label can serve both `break` and `continue`, which removes the old pair of `goto`
  labels at the end of the body and after the loop.

### Refactoring guidance

- Replace a Boolean "found" flag that's re-checked at each level with `break label;`.
- Replace `goto END;` placed right after a loop with `break label;`.
- Replace `goto NEXT;` with `NEXT: ;` at the end of the body with `continue label;`.
- The **IDE0410** analyzer ("Use labeled jump statement") flags these patterns and offers fixes. Its
  option is `csharp_style_prefer_labeled_jump_statements = true|false` (default `true`). Disable it
  with `dotnet_diagnostic.IDE0410.severity = none`.
- Extracting a method is still often cleaner. Use labeled jumps when the loops share many locals or
  extraction would need tuples or `out` parameters.

---

## 6. Non-virtual static interface members on older runtimes

This only matters for libraries targeting .NET Framework or `netstandard`, where C# 15 now allows
non-virtual `static` interface members without runtime default-interface-method support; a
single-TFM `net11.0` app already had them.

---

## 7. Memory safety model (preview)

The .NET 11 SDK previews a redesign of `unsafe` (the "C# 16" preview language version plus the
`updated-memory-safety-rules` feature flag): pointer types, `&`, `fixed` and `sizeof` become safe,
`unsafe` on a member makes its *callers* need an unsafe context, and `safe` and `unsafe(expression)`
are added. It isn't part of shipped C# 15, and this setup sets no `LangVersion`, so don't enable it
unless the user asks for it. If you ever need it, read the
[unsafe-code reference](https://learn.microsoft.com/dotnet/csharp/language-reference/unsafe-code#the-updated-memory-safety-model-preview)
and the [spec](https://learn.microsoft.com/dotnet/csharp/language-reference/proposals/unsafe-evolution).

---

## 8. Other compiler breaking changes in the .NET 11 SDK

Watch for these when you upgrade. The list matches the GA
[compiler breaking changes](https://learn.microsoft.com/dotnet/csharp/whats-new/breaking-changes/compiler%20breaking%20changes%20-%20dotnet%2011)
page. Its three memory-safety entries (pointer types in safe code, `safe` as a keyword, CS9363 on
members with pointer parameters) apply only at the preview language version and are left out.

- `[with(x, y), z]` is now collection arguments, not a call to a method named `with`, at
  LangVersion 15 or later. Use `@with(x, y)` to call the method.
- `union Foo;` inside a type can now parse as a union declaration (CS9370). Use `@union`.
- A type named `closed` needs `@closed` (CS9380), and fields of that type may produce CS1519.
- A `Span<T>`/`ReadOnlySpan<T>` collection expression now has *declaration-block* safe-context.
  Assigning a loop-local `Span<int> items = [x];` to an outer `scoped` span is now an error. Use an
  array, or hoist the span out of the loop.
- `nameof(this.P)` inside an attribute is now an error. Write `nameof(P)`.
- `(X.Y) when` in a switch-expression arm now parses as the constant pattern `(X.Y)` followed by a
  `when` clause, not as a cast.
- `x && y`, where `x` is statically an interface type and `y` is `dynamic`, is now error CS7083.
  Cast `x` to a concrete type or to `dynamic`.
- Synthesized `ref readonly`-returning delegates and `ref readonly` local functions now need
  `System.Runtime.InteropServices.InAttribute` (CS0518 if it's missing).

---

## 9. Agent checklist

- [ ] Confirm the project is on C# 15 (`net11.0`, or an explicit `LangVersion` of 15). Don't add
      `latest`.
- [ ] Use `[with(...), ...]` instead of construct-then-add boilerplate when a capacity, comparer or
      constructor argument matters. Never use it with arrays or spans.
- [ ] Model "one of these types" with `union`. Model "one of my subclasses" with `closed`. Switch
      on the union or the closed base, not on `.Value` or `object`.
- [ ] In exhaustive switches, prefer explicit `null` arms over `_`, and always handle `null` when
      default union values or nullable inputs can arrive.
- [ ] Seal the leaves of closed hierarchies, and treat their subtype lists as public API.
- [ ] Hand-write a union with `TryGetValue`/`HasValue` for value-type cases on hot paths.
- [ ] Give each labeled loop a unique label in the method. `continue` never targets a `switch`.
- [ ] Don't use extension indexers on arrays or strings, or inside expression trees and
      `IQueryable` queries.
- [ ] Return failures through the project's `Result` type, not a new union.
- [ ] Adapt samples to `.editorconfig` (no `var`, braces, no `_` prefix, `// !` on every `!`), and
      check `Hlibz.TypeRules.Analyzers` accepts any `closed`/`union` type.
- [ ] Don't enable the memory-safety preview.

## Diagnostic quick reference

| Diagnostic | Meaning in C# 15 context |
| --- | --- |
| CS8121 | A type pattern isn't compatible with any union case type (for example `pet is Pet`). |
| CS8509 | Switch not exhaustive: a missing union case, or an inaccessible closed-hierarchy subtype. |
| CS8655 | Union contents are maybe-null and there's no `null` arm. |
| CS8510 | Unreachable arm (a base arm after its subtypes, or `Car` before `Sedan`). |
| CS0121 / CS0411 | `with(...)` arguments don't pick overloads or infer type arguments. |
| CS9370 / CS9380 / CS1519 | `union`/`closed` used as an identifier. Escape it with `@`. |
| `SwitchExpressionException` | Run time: a `default` union (null contents) reached a switch with no `null` arm. |

## Sources

- What's new in C# 15: https://learn.microsoft.com/dotnet/csharp/whats-new/csharp-15
- Collection expressions (arguments): https://learn.microsoft.com/dotnet/csharp/language-reference/operators/collection-expressions#collection-expression-arguments
- Spec, collection expression arguments: https://learn.microsoft.com/dotnet/csharp/language-reference/proposals/csharp-15.0/collection-expression-arguments
- Union types: https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/union
- Spec, unions: https://learn.microsoft.com/dotnet/csharp/language-reference/proposals/csharp-15.0/unions
- `closed` modifier: https://learn.microsoft.com/dotnet/csharp/language-reference/keywords/closed
- Patterns (closed hierarchy and union patterns): https://learn.microsoft.com/dotnet/csharp/language-reference/operators/patterns
- Spec, closed hierarchies: https://learn.microsoft.com/dotnet/csharp/language-reference/proposals/csharp-15.0/closed-hierarchies
- Extension members (indexers): https://learn.microsoft.com/dotnet/csharp/language-reference/keywords/extension#extension-indexers
- Spec, extension indexers: https://learn.microsoft.com/dotnet/csharp/language-reference/proposals/csharp-15.0/extension-indexers
- Jump statements: https://learn.microsoft.com/dotnet/csharp/language-reference/statements/jump-statements
- Spec, labeled break/continue: https://learn.microsoft.com/dotnet/csharp/language-reference/proposals/csharp-15.0/labeled-break-continue
- IDE0410: https://learn.microsoft.com/dotnet/fundamentals/code-analysis/style-rules/ide0410
- Interface static members and runtime support: https://learn.microsoft.com/dotnet/csharp/language-reference/keywords/interface#static-interface-members-and-runtime-support
- Unsafe code (updated memory safety model): https://learn.microsoft.com/dotnet/csharp/language-reference/unsafe-code
- Spec, memory safety: https://learn.microsoft.com/dotnet/csharp/language-reference/proposals/unsafe-evolution
- Compiler options (enabling the memory safety rules): https://learn.microsoft.com/dotnet/csharp/language-reference/compiler-options/language#enable-the-updated-memory-safety-rules
- Compiler breaking changes in .NET 11: https://learn.microsoft.com/dotnet/csharp/whats-new/breaking-changes/compiler%20breaking%20changes%20-%20dotnet%2011
- Roslyn language feature status: https://github.com/dotnet/roslyn/blob/main/docs/Language%20Feature%20Status.md

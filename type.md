The concepts [[class]] and type are synonymous and represent prototypic [[schema]]tics of data.

[[code]] and [[data]] in [[Wap]] is a tree of [[node]]s.
A node has a [[type]], which is itself a node (object/class), 
not to be confused with the [[kind]] of a node which are primitive internal type enums used in serialization.

# Types

Types in Wap can be added to [[variable]]s with a colon:
```
i: integer = 7
```
<!-- dropped (user via the interviewer): `i is 7 as integer`, `i as integer is 7`, the C-style `integer i=7` -->
The `as` keyword eventually adds a cast to the guaranteed type.

The `as` keyword also denotes [[return]] types of functions, which is no coincidence:
philosophically [[charged]] variables are just [[closure]]s without parameters.

# typed arrays

A [[list]] in Wap is typed with `list of`:

```
letters: list of char
```
<!-- dropped (user via the interviewer): `letters : chars`, `letters = chars`, `letters = char[]`, `letters = [char]` -->

## fixed length typed lists

```wasp
letters = char[3]
```
<!-- dropped (user via the interviewer): `26 * char`, a type multiplied -->

<!-- dropped: `N * person` needs a defined person type/value that multiplies like char
```text
friends = 3 * person
```
-->

# typed arguments
A typed [[argument]] names its type after a colon:

```
fib(n: int) as int := if n < 2 then n else fib(n - 1) + fib(n - 2)
```
<!-- dropped (user via the interviewer): the bare head `fibonacci number = …` and `fib of int = …` -->

Types can have [[alias]]es and [[cast]] operators to keep the forest of types clean.

When scripting or writing small projects, developers may chose to omit types thanks to [[type-inference]].
Otherwise adding types is encouraged, though never obligatory.

An omitted type and `any` are not the same: `f(x)` asks the compiler to infer the type and build a fitting version,
`f(x: any)` takes every value boxed (as a [[node]]) and decides at run time. See [[function]] "Untyped and `any`
parameters".

<!-- dropped (user via the interviewer): `type Human = { name: string; age: number; }`, a class is `class Human {name: text; age: number}` -->
## Optional types

Wap is an optionally typed language meaning types are allowed but not strictly required.
Types on variables and parameters are encouraged and often helpful for the compiler and humans, but mostly optional due to [[type inference]].
<!-- dropped (user via the interviewer): optional values `contact { name required, phone number, email optional }` with types inferred by type matching -->

### Unions

`or` (or `|`) joins types: the place takes a value of either, and refuses others:

```wap
s: int or text = 3     // fine, as is "three"
p: int | text = [1]    // error: a list is no int or text
```

Unions work for variables, fields, parameters and result types (`def f(x) as int or text {…}`), and with classes:
`s: Circle or Square`. `x is (int or text)` tests one.

A union can also type the first parameter of a function. A following comparison applies to the function's result:

```wap
f(v: int or text) := v; [f(2), f("a")]                      // [2, "a"]
f(x: int or text) := if x is int then x else 0; f 2 < 3     // yes
```

`type` reports the inferred element type of a list when one is known:

```wap
type([1/2, 3/4])    // list of exact
```

### Empty fields

A field holds ø only when its type says so with `?`. A class whose field needs its own class can never be built:

```wap
class Tree{left: Tree?; v:int}   // left may be ø
class Node{next: Node; v:int}    // error: next can never be filled; fix: next: Node?
```

<!-- dropped (user via the interviewer): C# 10 style per-file `namespace test; class Foo;` declarations, the IDE support line, and namespace's alias context -->

# Classes

Classes are the types a program defines:

```
class Address{street: text; city: text?}
class person{name: text; email: text?; address: Address}
```

## Callable instances

An instance with a `call` method can be called like a function. The method receives the instance and the arguments:

```wap
class A { k: int; call(x) := x + k }; a = A(1); [a(2), A(10)(2)]   // [3, 12]
```

A separately defined `call(a: A, x)` also works; a value can be passed to the instance with `x |> a`.

Classes are product types; [[enum]]s and unions are the sum types.
<!-- hidden (user via the interviewer): algebraic datatype musings, Elm's WebData, finite limits and colimits, exponential types -->

# Records and equality

By default all [[data]] and all classes in Wap that dont define their own [[equality]] [[method]] are records:
Records are distinct from classes in that record types use value-based equality. Two variables of a record type are
equal if the record type definitions are identical, and if for every field, the values in both records are equal. See [[equality]].

# Functions, methods, properties

Record types in Wap are the same as other class types, as all methods live outside classes, just like in [[julia]],
via multi-[[dispatch]]:

```wasp
class person{}
class dog{}
to kill a person { "BYE!" }
to kill a dog { "WUF!" }
```

(`tell him` / `tell it` English forms are separate; the dispatch needs declared classes.)

The register for functions including their [[properties]] exists separately in memory.

### Representation

A variable constructed with `let` or `const` has a fixed type, others give a warning when changed.
Such a variable holds the type both values meet in from its first value on: `x = 1; x = "a"` makes x an any, with
the warning. A map whose value type would hold itself holds any: `out = {}; section = out; section = {};
out["a"] = section` makes out a `map<text, any>`.
an int widening to a float is always fine and a list without a declared type stays a list of any.
`type(ø)` is `class empty` or `empty`

## Foreign type names and generic letters

Kotlin and Java type names (Int, Long, Double, Float, String, Boolean, Char) are aliases of int, float, text, bool and
codepoint, with a hint naming the wap word; a program's own `class Int` shadows them. A declared alias wins over the
one-letter generic reading: after `type T = int`, `f(x: T)` takes ints. `n is Key(h, Op.Define, b)` matches a node
case and binds its parts.

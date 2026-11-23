# Arrays and Vectors
Arrays are [[list]]s of fixed type and possibly predefined length.
Vectors are (numerical) lists of fixed type and fixed length.

```
xs = int[10]   // ten zeros
```
<!-- dropped (user 2026-11-23), and the `linear` word: `x:int[10]`, `y:char[20]` declared without a value, `z:person[]` -->

Note that in Wap, [[char]] is shorthand for utf-8 character ( [[codepoint]] )

<!-- internal: Wap arrays are allocated in wasm linear memory, thus on 'heap' so to speak. -->

`int[n]` and `float[n]` are n zeros. Such a list reads and writes like any
other: `xs = int[3]; xs#1 = 4; xs` is `[4, 0, 0]`, and `for x in xs`, `#xs` and passing it to a function work.

<!-- Todo: python style array or hash initialization: a=[] b={} (works, see [[list]]) -->

`vector<person>` gets the fix-it `persons`: a list of a type is written as its plural.

# Tuples
A tuple is a [[list]] with fixed length and fixed size.
A named tuple is a map with fixed keys, length and size.

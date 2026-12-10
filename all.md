The [[all]] keyword takes a [[block]] making it a [[functor]] similar to [[map]]:
`all files{ delete it }`

If no block is given, then

The `all` keyword is a destructor, splicing a list into its items.

It is usually not needed: 

All functions are automatically [[broadcasting]] on lists and pair values:

In some cases the destructor `all` can differentiate between function signatures:

`double all [1, 2]` maps (`[2, 4]`); `all xs are even` and `is any xs even` test every or some element.

`all X are P` is `for x: X { P }` with `it` the item. P is read as with `that are` ([[iteration]]): a word is
called on the item, `are even` is `it.even`, which is `even(it)` ([[function]]); P starting with an operator takes
the item on its left, `are > 0` is `it > 0`; P naming `it` stays as written, `are it * it < 100`.
`xs that are even` keeps the items, `all xs are even` says yes or no.
Over a list or a finite type (an enum, a range) it computes; over an unbounded type, `all positive are > 0`, it is
a statement to prove ([[law]], [[decidability]]).

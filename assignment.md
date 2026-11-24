The three binding operators differ in *when* the right side is evaluated (vocabulary and specification: [[charged]]):
```text
# three ways to bind x, one per line
x = y*y     # a value: evaluated now
x := y*y    # charged: evaluated at every use
x := {y*y}  # a block, run by x()
```
With a function on the right the two meet: `f := x => x*2` and `f := sum | sqrt` bind the function, as `=` does,
but a bare name stays charged: `pwd := cwd` runs `cwd` at every use, while `h = square` names the function itself
([[charged]]).
<!-- dropped: `x be y*y`, and the uncharged `x : y*y` outside braces (in braces `key: value` is data) -->
# Precedence
`:=` and `=` bind lower than a list of spaced values: `a = b c` is `a = (b c)`, and `a := b c` is `a := (b c)`.
After `to` a definition head needs no parentheses: `to square x := x*x`.
<!-- dropped: `:` binding highest, `a : b c` as `(a:b) c`, the head `to square x: x*x` -->

In a type, `:` declares a field: `class Person { name:String age:i64 }`.

# Assignment and [[object]] [[creation]]
```
Foo(bar: 3)   # object creation
foo = {bar: 3} # variable assignment
```
An item's assignment works out its right side first, then reads the list it changes, as Python does: in
`xs#1 = grown()`, if grown() replaces xs, the new list gets the item.

## variables vs functions
Names parted by commas take a list's items:
```
name, age, source = "Crystal, 123, GitHub".split(", ")
```
<!-- dropped: `foo{bar:3}` and `foo:{bar:3}` (object creation is `Foo(bar: 3)`), and the mixed `name age, source := …` -->

# [[=]]

The [[operator]] `=` acts as [[variable]] [[assignment]], [[function]] [[declaration]] (`square(x) = x*x`), and inside
an `if`/`while` condition as [[equality]] [[comparison]] ([[Footguns]]). The
keyword `is` is always a comparison.

R's `x <- 3` assigns, with a note; glued `x<-3` is an error naming both readings (`x < -3`).

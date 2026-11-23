**Code** is [[data]] that is charged: a program is code, a data file is data. When each part of a program runs, and the
vocabulary (value, charged, uncharged, [[block]], [[closure]]) is specified in [[charged]].

`x := e` keeps `e` as a block that a call, `x()`, runs later.
<!-- dropped (user 2026-11-23): `code e` and `block e` as words that keep a block -->

A definition can be written in many notations; after parsing they are identical:
```text
square := it * it
to square a number {
    return number times number
}
def square(x: number) { x * x }
```
<!-- dropped (user 2026-11-23): lispy `(def square (number x) (times x x))` a head without `to`, `square a number := number times number` -->

[[Expression]]s can be grouped as normal [[list]]s, however curly braces `{}` are the preferred enclosure.

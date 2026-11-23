**Code** is [[data]] that is charged: a program is code, a data file is data. When each part of a program runs, and the
vocabulary (value, charged, uncharged, [[block]], [[closure]]) is specified in [[charged]].

`code e` is a synonym of `block e`: it keeps `e` as a block that a call, `x()`, runs later.

A definition can be written in many notations; after parsing they are identical:
```text
square := it * it
to square a number {
    return number times number
}
def square(number x): x * x
```
<!-- dropped (user 2026-11-23): lispy `(def square (number x) (times x x))` (card lisp-definition); a head without `to`, `square a number := number times number` -->

[[Expression]]s can be grouped as normal [[list]]s, however curly braces `{}` are the preferred enclosure.

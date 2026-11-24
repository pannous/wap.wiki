A subtype is a type whose values are some of the values of another type. `where` names them by a condition:

```wap
type char = text where #it == 1
type positive = int where it > 0
type adult = person where it.age >= 18
```

The sized whole numbers are subtypes of `int` the same way: `i32` is an `int where` the value fits in 32 bits.

A char is a text of length 1: every char is a text, and a text is a char when its length is 1. `it` is the value the
condition speaks of.

# Filling a subtype

A value fills a subtype place when its condition holds. The compiler sees that it holds by computing it, by what it
knows at that place, or by checking it when the program runs ([[type]] "Proved or checked"):

```wap
c: char = "a"                      // fine: #"a" == 1
d: char = "ab"                     // refused: "ab" is no char, #"ab" == 1 does not hold
line = read_line()
if #line == 1 { e: char = line }   // fine: inside the if, the condition is known
f = line as char                   // checked when the program runs
```

A parameter may carry the condition itself, and then it is known inside the function:

```wap
initial(name: text where #it > 0): char := name#1     // fine: name has a first character
initial("Ada")                                        // "A"
initial("")                                           // refused: #"" > 0 does not hold
```

`is` asks whether a value meets the condition:

```wap
"a" is char          // yes
"ab" is char         // no
3 is i32             // yes
3_000_000_000 is i32 // no
```

# Using a subtype as its type

A value of a subtype is a value of its type, at no cost: a char is stored as its text, and every text word takes it:

```wap
shout(t: text) := t.upper + "!"
c: char = "a"
shout(c)             // "A!"
c + "b"              // "ab", a text
```

Two chars are equal exactly when their texts are.

# A new type from an old one

`type Color < int` makes a new type whose values are ints. A Color converts to an int wherever an int is wanted, and
Color may have words of its own, its printing too:

```wap
type Color < int
text(c: Color): text := "color " + (c as int)
"" + (5 as Color)    // "color 5"
(5 as Color) + 1     // 6, a plain int
3 is Color           // yes
```

`<` with a condition makes a new type of the values that meet it:

```wap
type Port < int where 0 <= it and it < 65536
p = 8080 as Port
```

# Types that take values

A subtype may depend on values, which makes types like these:

```wap
type vector(T, n: nat) = list<T> where #it == n
type index(xs: list<T>) = nat where 1 <= it and it <= #xs
```

`[1, 2, 3]` is a `vector(int, 3)`, and `xs#i` with an `i` of type `index(xs)` needs no check when the program runs.
See [[type]] "Types that depend on values".

A type may hold a subtype of itself, a sized list of its own values:

```wap
class Quad { parts: vector(Quad, 4) }
enum Tree { leaf, node(children: vector(Tree, 2)) }
```

The condition holds of every value inside it too: `node([leaf, leaf])` is a `Tree`, and `node([leaf])` is refused
where a `Tree` is wanted, since `#it == 2` does not hold of its children.

See also: [[type]] · [[alias]] · [[char]] · [[proposition]] · [[proof]]

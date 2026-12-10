<!--  TODO predicate ?  -->
A proposition is a statement that may be true: `2 + 2 == 4`, `x > 0`, `every item of xs is positive`. In wap a
proposition is a type, and a [[proof]] of it is a value of that type. A true proposition has proofs; a false one has
none.

```wap
type of (2 + 2 == 4)       // bool; where a proposition is wanted it is one
type of (2 + 2 == 5)       // bool; where a proposition is wanted it is one, though a false one
```

`Prop` is the [[universe]] of propositions.

# Writing propositions

| a proposition | says | a proof of it is |
|---|---|---|
| `a == b` | a and b are equal | `refl`, when both sides compute to the same |
| `A and B` | both hold | a proof of each |
| `A or B` | one holds | a proof of one of them |
| `A implies B` (also `A ⇒ B`) | B holds whenever A does | a function from proofs of A to proofs of B |
| `not A` | A does not hold | a function from proofs of A to a proof of `False` |
| `for x: T` on a line before `P(x)` | P holds of every x | a function giving a proof for each x |
| `exists x: T where P(x)` | P holds of some x | an x and a proof of P for it: `Exists.witness(2, refl)` proves `exists n: nat where n + n == 4` |
| `True` | nothing | `True.intro` |
| `False` | everything | none: there is no proof of False |

`for` can be substituted with `∀` everywhere, including declarative statements `∀ i in 10: print i`
`exists` can always be written as `∃`, canonical depending on `wap format` taste. (see --help for own [[style-guide]] rules)
<!-- todo ∃ in normal code ∃ friend {it.age>34} ? -->

```wap
law both: 1 < 2 and 2 < 3
law some_sum: exists n: nat where n + n == 4
law doubled:
  for n: nat
  n + n == 2 * n
```

`for n: nat` before a statement is the same as a parameter: `law doubled(n: nat): n + n == 2 * n` says it too.

# Equality

`a == b` is the proposition that a and b are equal. Its one proof is `refl`, which proves `a == a`; it proves `a == b`
too whenever a and b compute to the same value:

```wap
law four: 2 + 2 == 4 := refl
law five: 2 + 2 == 5 := refl     // refused: 2 + 2 computes to 4, not 5
```

`==` is a type's own test. For enums, classes, lists, texts and whole numbers it is the test wap derives from their
parts, and that test is equality: equal values by it can stand for each other everywhere, and laws rewrite with it.
Floats are the exception: `y == y` is no when y is NaN.

Equal values can stand for each other everywhere: in a value, in a type, in a proof. Two functions are equal when they
give equal results for every argument; two propositions are equal when each implies the other.

# Conditions

A comparison in an `if`, a `while` or a place that wants a bool is a proposition that wap decides: it computes yes or
no. Inside the branch, the condition is a known fact:

```wap
line = read_line()
if #line == 1 { c: char = line }   // fine: inside the if, #line == 1 is known
```

An `if` or a `while` on a proposition that cannot be decided is refused, naming it:

```wap
if exists n: nat where n * n == 2 { … }     // refused: wap cannot decide whether some n has n * n == 2
```

# Families of propositions

An [[enum]] can define a proposition with an argument, by saying how it can be proved:

```wap
enum Even: nat -> Prop { zero: Even(0), step(e: Even(n)): Even(n + 2) }
```

`nat -> Prop` after the name says that Even takes a number and gives a proposition; each case says which one it
proves. `n` in `step` is a letter the compiler finds.

`Even(0)` is proved by `Even.zero`, `Even(4)` by `Even.step(Even.step(Even.zero))`, and `Even(3)` has no proof.

Two such enums may name each other; here Even is defined together with Odd:

```wap
enum Even: nat -> Prop { zero: Even(0), next(o: Odd(n)): Even(n + 1) }
enum Odd: nat -> Prop { next(e: Even(n)): Odd(n + 1) }
```

# What a proof keeps to itself

All proofs of one proposition are equal: a proof says *that* something holds, never anything more. So no value can
be read out of a proof:

```wap
which(p: A or B): bool := match p { left(a) => yes; right(b) => no }    // refused: a proof cannot decide data
```

To know which side holds, test it as a condition, or prove it as data with a value of `A or B` in a [[type]], not in
`Prop`.

For the same reason, the x of an `exists` stays inside proofs; a program that needs the x computes it. Where data may
come from a proof, and how a condition is both a bool and a proposition: [[decidability]].

# Logic with excluded middle

wap's logic is classical: "A or not A" holds for every A, and an x may be chosen from an `exists`. Every proof that
uses them names them in its report ([[proof]] "What a proof rests on"), and a value defined through them is
Noncomputable ([[effects]]): proofs use it, code never runs it ([[decidability]]).

See also: [[proof]] · [[law|laws]] · [[type]] · [[universe]] · [[subtype]] · dependent [[type]]

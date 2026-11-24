A proof shows that a [[proposition]] holds. In wap a proof is a value, and its type is the proposition it proves: a
program that has the right type is a proof, and the compiler checks it like any other program.

# Laws with and without proofs

A [[law|laws]] states a proposition. Without a proof, wap tests it, and proves it where it can:

```wap
double(n: nat): nat := match n { zero => 0; successor(k) => double(k) + 2 }
law double(n) == n + n
```

After `:=` a law carries its own proof:

```wap
law double_even(n: nat): Even(double(n)) :=
	match n { zero => Even.zero; successor(k) => Even.step(double_even(k)) }
```

`law name(parameters): statement := proof` is a function: for each `n` it gives a proof of `Even(double(n))`.

# Ways to prove

**By computing.** `refl` proves an equation whose two sides compute to the same:

```wap
law four: 2 + 2 == 4 := refl
law double_three: double(3) == 6 := refl
```

**By cases.** A `match` proves a statement for each case of a value; it must cover every case.

**By induction.** Inside its own proof, a law may call itself on a smaller value: `double_even(k)` above is the
statement for `k`, used to prove it for `successor(k)`.

**By other laws.** A proved law is used by calling it, like a function: `add_commutes(a, b)` is a proof of
`a + b == b + a`.

**By the provers.** `by` hands the rest to wap's provers, with the laws they may use:

```wap
law swap(a: int, b: int): a + b + 0 == b + a := by add_zero, add_commutes
```

**By a chain of steps.** `chain` writes equal steps, each with its reason:

```wap
law swap_steps(a: int, b: int): a + b + 0 == b + a := chain
	a + b + 0
	== a + b       by add_zero
	== b + a       by add_commutes
```

**Left open.** `assume` leaves a gap to fill later. The law counts as proved for the laws after it, and every report
says that it is assumed:

```wap
law hard(n: nat): n * n >= n := assume
```

# Checking proofs: `wap verify`

`wap verify file.wap` checks every law and prints one verdict per law:

- `Proved`: the law holds for every value; its proof was checked.
- `Tested`: every tested value holds, but nobody has proved it yet.
- `FAILED, counterexample n = 1`: a tested value breaks the law.
- `Assumed`: the law rests on an `assume`.

It exits 1 when a law fails. A wrong proof is refused when the program is compiled, showing the statement it proves
and the one it should:

```wap
law wrong(n: nat): Even(double(n)) := Even.zero    // refused: Even.zero proves Even(0), not Even(double(n))
```

# What a proof rests on

`axioms of` lists every axiom a law or a function rests on:

```wap
axioms of double_even         // []
axioms of hard                // [hard], an assume
```

`axiom name: statement` adds an axiom: a statement taken as true without proof. It is the only way to add one, and
every report that rests on it names it.

```wap
axiom twin_primes:
	for n: nat
	exists p: nat where p > n and prime(p) and prime(p + 2)
```

# A proof computes and ends

A proof must be a value: a function that may run forever, raise an error or act on the world proves nothing, and is
refused where a proof is wanted ([[effects]]):

```wap
loop(): False := loop()        // fine as a program: it runs, and has the effect Div
law oops: False := loop()      // refused: loop may not end, and a proof must
law oops2: False := raise "no" // refused: a proof cannot raise
```

Only Proved laws prove: a proof that uses a law that is only Tested is refused, naming that law.

# The recursor of an enum

Every `match` and every recursion over an [[enum]] is made of the enum's recursor, `nat.recursor` for `nat`. A program
rarely calls it; see [[enum]] "The recursor".

See also: [[laws]] · [[proposition]] · [[type]] · [[quotient]] · [[universe]]

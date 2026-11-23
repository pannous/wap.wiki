
The opposite of **[[pure]]** [[function]]s are [[input]], [[output]], [[io]] and [[random]] functions.

<!-- dropped (interviewer OK 2026-11-23): planned: these predicates (card purity-predicates)
```text
time := now
time.input? true # reads time from system
time.random? true # time changes and is somewhat random
time.output? false
```
-->

Are not all input functions random? No, in some cases, some stability can be assumed on the input.

[[Todo]] Pure functions can/cannot[[?]] be tainted by io arguments
```text
# sketch
square:=x*x # pure
square random # pure: random is only invoked once as argument
vs
square random == random()*random()
```


Todo: rename/add? [[changing]] functions vs random
`use random` ([lib/random.wap](https://github.com/pannous/wap/blob/main/lib/random.wap)): `random()` is a float from 0 up
to 1. `random(a, b)` of fractions is a float from a up to b, and of two whole numbers a whole number from a to b, both
ends included (a die: `random(1, 6)`; `random(1.0, 6.0)` stays below 6.0). `random_below(n)` is a whole number from 0 up
to n; `choice(xs)`, `shuffle(xs)` (a new list), `sample(xs, k)`, `weighted_choice(xs, weights)` and `normal(mean, sd)`
draw from lists and distributions. `seed(42)` makes a run repeat. A generator of its own: `rng = Random(seed: 42);
rng.next()`. These are splitmix64 pseudo-random numbers, not for secrets: secrets take `random_bytes(n)`, the host's
WASI random_get mixed with the clock by xor, and `uuid()` built on it<!-- not yet -->.

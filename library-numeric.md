# Numerics

Root finding (bisection, Newton), adaptive Simpson integration, linear interpolation and polynomials (coefficients highest power first): evaluation, derivative, roots, least-squares fit.

```wap
use numeric
```

## Examples

```wap
root(x => x * x - 2, 0, 2)
```
→ `1.4142135623724243`

```wap
integrate(x => x * x, 0, 3)
```
→ `9`

```wap
poly_roots([1, -3, 2])
```
→ `[0.5, 1]`

```wap
linear_interpolate([0, 10], [0, 100], 2.5)
```
→ `25`

```wap
polyfit([0, 1, 2], [1, 3, 5], 1)
```
→ `[1, 2]`

Source: [lib/numeric.wap](https://github.com/pannous/warp/blob/main/lib/numeric.warp). Back to the [[library reference|library-reference]].

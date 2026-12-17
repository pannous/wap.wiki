# Fractions  

Exact fractions as a library class: `fraction(1, 4)` is the Fraction 1/4, kept in lowest terms with the sign on the numerator; `+ - * /`, the comparisons and ints on either side work on it. Parsing "1 1/2" and decimals, exact float values, limit_denominator, mixed numbers and continued fractions. `text(x)` writes a Fraction as `3/2`, mixed_text as `1 1/2`. A bare `1/4` is the exact quarter, as `fraction(1, 4)` is ([[number]]: divisions are exact).  

```wap
use fractions
```

## Examples  

Each result was printed by running `use <module>`, the lines before the last, then `print(…)` of the last line; texts print without quotes.  

```wap
mixed_text(parse_fraction("1 1/2") + fraction(1, 4))
```
→ `1 3/4`  

```wap
mixed_text(parse_fraction("7/4"))
```
→ `1 3/4`  

```wap
text(from_decimal("0.125"))
```
→ `1/8`  

```wap
mixed_text(limit_denominator(3.14159265, 100))
```
→ `3 14/99`  

```wap
continued_fraction(parse_fraction("415/93"))
```
→ `[4, 2, 6, 7]`  

```wap
text(from_float(0.1))
```
→ `3602879701896397/36028797018963968`  

```wap
text(fraction(6, -8))
```
→ `-3/4`  

Source: [lib/fractions.wap](https://github.com/pannous/wap/blob/main/lib/fractions.wap). Back to the [[library reference|library-reference]].  

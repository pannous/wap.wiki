# Matrices: solve, inverse, determinant  

Linear systems and matrices as lists of rows: Gaussian elimination with partial pivoting; a singular matrix raises.  

```wap
use matrix
```

## Examples  

```wap
determinant [[1, 2], [3, 4]]
```
→ `-2`  

```wap
solve [[2, 1], [1, 3]] [3, 5]
```
→ `[0.8, 1.4]`  

```wap
inverse [[4, 7], [2, 6]]
```
→ `[[0.6000000000000001, -0.7000000000000001], [-0.2, 0.4]]`  

Source: [lib/matrix.wap](https://github.com/pannous/wap/blob/main/lib/matrix.wap). Back to the [[library reference|library-reference]].  

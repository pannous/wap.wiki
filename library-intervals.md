# Intervals  

Extents [lo, hi) or closed [lo, hi] over numbers <!-- time Instants: not yet, wap has none -->: overlap, intersection, union, merging, free slots (subtract) and an IntervalSet with stabbing queries.  

```wap
use intervals
```

## Examples  

```wap
extents_overlap(extent(1, 3), extent(3, 5))
```
→ `no`  

```wap
merge_intervals([extent(5, 7), extent(1, 3), extent(2, 4)]).map(e => e.text())
```
→ `["[1, 4)", "[5, 7)"]`  

```wap
subtract_intervals(extent(0, 10), [extent(2, 3), extent(8, 12)]).map(e => e.text())
```
→ `["[0, 2)", "[3, 8)"]`  

```wap
interval_set([extent(0, 10), extent(5, 20)]).stabbing(7).map(e => e.text())
```
→ `["[0, 10)", "[5, 20)"]`  

```wap
total_length([extent(1, 3), extent(2, 6)])
```
→ `5`  

Source: [lib/intervals.wap](https://github.com/pannous/wap/blob/main/lib/intervals.wap). Back to the [[library reference|library-reference]].  

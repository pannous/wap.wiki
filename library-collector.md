# The collector

A program run by the native wap keeps its values in one heap of a fixed size, 2 GB unless `--heap-mb <n>` says
otherwise ([[cli]]). The collector frees what the program no longer reaches whenever the heap is full; a program whose
live values outgrow half the heap stops, saying so.

```wap
use collector
```

`collect()` collects the heap now.

## Examples

```wap
use collector
for round in 1 upto 40 { xs = (1 upto 500000).map(i => i); collect() }
print "done"
```
→ `done`, in a 64 MB heap (`wap --heap-mb 64 collected.wap`)

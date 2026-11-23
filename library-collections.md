# Collections

Classes over a list: Stack, Queue, Deque, Set, Counter, PriorityQueue, LRUCache and Ring (a push into a full ring drops its oldest item and gives it), with Python's and Java's method names as aliases (append, offer, poll, appendleft, popleft, put).

```wap
use collections
```

## Examples

Each result was printed by running `use <module>`, the lines before the last, then `print(…)` of the last line; texts print without quotes.

```wap
s = Stack()
s.push(1)
s.push(2)
[s.pop(), s.size()]
```
→ `[2, 1]`

```wap
q = Queue([1, 2, 3])
q.enqueue(4)
[q.dequeue(), q.size()]
```
→ `[1, 3]`

```wap
c = Counter(["a", "b", "a", "c", "a"])
[c.get("a"), c.most_common()]
```
→ `[3, 'a']`

```wap
pq = PriorityQueue([5, 1, 3])
[pq.pop(), pq.pop()]
```
→ `[1, 3]`

```wap
Set([1, 2, 3]).intersection(Set([2, 3, 4])).items
```
→ `[2, 3]`

```wap
r = Ring(3)
for x in [10, 20, 30] { r.push(x) }
[r.push(40), r.to_list()]
```
→ `[10, [20, 30, 40]]`

Source: [lib/collections.wap](https://github.com/pannous/wap/blob/main/lib/collections.wap). Back to the [[library reference|library-reference]].

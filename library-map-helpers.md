# Map helpers  

Nested maps: deep merge, paths into nested maps, filtering entries and renaming keys; each gives a new map. A path is a list of map keys and 0-based list positions; get_path gives ø where the path leaves the data.  

```wap
use map
```

## Examples  

```wap
deep_merge({a: 1, b: {c: 2}}, {b: {d: 3}})
```
→ `{a: 1, b: {c: 2, d: 3}}`  

```wap
get_path({server: {port: 8080}}, ["server", "port"])
```
→ `8080`  

```wap
set_path({server: {port: 8080}}, ["server", "host"], "localhost")
```
→ `{server: {port: 8080, host: "localhost"}}`  

```wap
transform_keys({a: 1, b: 2}, k => upper(k))
```
→ `{A: 1, B: 2}`  

```wap
filter_entries({a: 1, b: 2, c: 3}, (k, v) => v > 1)
```
→ `{b: 2, c: 3}`  

`copy(m)` is a new map of the same entries, which grows apart from the first.  

```wap
copied = copy({a: 1}); copied["b"] = 2
```
→ `copied` is `{a: 1, b: 2}`, the first still `{a: 1}`  

Source: [lib/map.wap](https://github.com/pannous/wap/blob/main/lib/map.wap). Back to the [[library reference|library-reference]].  

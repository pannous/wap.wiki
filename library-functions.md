# Functions over functions  

memoize, retry with a doubling delay, throttle and debounce. A function changing a main-level variable needs it declared global.  

```wap
use functions
```

## Examples  

Each result was printed by running `use <module>`, the lines before the last, then `print(…)` of the last line; texts print without quotes.  

```wap
global calls = 0
slow(n) := { calls += 1; n * n }
fast = memoize slow
[fast(4), fast(4), calls]
```
→ `[16, 16, 1]`  

```wap
global tries = 0
flaky() := { tries += 1; if tries < 3 { raise "busy" }; "ok after " + text(tries) }
retry flaky 5 1
```
→ `ok after 3`  

Source: [lib/functions.wap](https://github.com/pannous/wap/blob/main/lib/functions.wap). Back to the [[library reference|library-reference]].  

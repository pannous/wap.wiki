# Examples

Hello World in Wap is  
`"Hello World"`  

The deep formal reason why this is a valid program is that the last object in a [[block]] is its [[return]] value and the last [[result]] in the root block of the main file is printed.

## data
«Data is Code and Code is Data»  
Everything in Wap is a [[node]], when it has children it is a [[list]], when the children are of type [[key]] it's a [[map]].
<!-- dropped (user 2026-11-23): `1 == [1] ≈ [a:1]` -->

## lists
`[ 1 2 3 ] == ( 1 2 3 ) == { 1 2 3 } == 1 2 3`
<!-- dropped (user 2026-11-23): unicode brackets as lists, 〔 1 2 3 〕〚…〛〖…〗『…』「…」 -->

`[ 1 2 3 ] + ( 4 5 ) == [1, 2, 3, 4, 5]`

## types
data can be [[type]]d as classes or [[wit]] [[schema]].
<!-- hidden (user 2026-11-23): WIT flags as a declaration form:
flags virtues={fast, safe, cheap}
virtues Warp_goal = fast+safe
Warp_goal.safe   # 1: a flags value is a record of bools (wit `flags`), {fast:1 safe:1 cheap:0}
-->

## data selectors
`{a:1 b:2}.b == 2`

tree data as first class citizen  
`{a:1 b:2 c:{d:3 e:4}}.c.d == 3`

### item selection

lists have a 0 based []index and 1 based #number selector:
```
x='abcde';x[0] == 'a'
x='abcde';x#4 == 'd'
```

## broadcasting
Functions operating on single elements are automatically applicable to lists
```wap
square(x) := x*x
square [1 2 3] == [1 4 9]
```
<!-- dropped (user 2026-11-23): bare `square 1 2 3` broadcasting; `x²` may need `x*x` depending on input method -->
Behavior can be refined via [[overloading]]

## folding (left associative)
```wap
sum := fold +; sum [1 2 3]
```

`fold +` takes one list argument (result `6`).
<!-- dropped (user 2026-11-23): bare `sum 1 2 3` as an auto-collected fold; "Keep the definition and call on one evaluation unit (`:`=`…; …`)" -->
## similarity operator
`1/3 ≈ 0.33333`

## modules
use math
sin π/2 == 1

Fibonacci in Wap is

```
fibonacci(n) := if n<2 then 1 else fibonacci(n - 1) + fibonacci(n - 2)
```

for more complete list of examples see [[syntax]]
<!-- older test collections:
https://github.com/pannous/wasp/tree/master/samples
https://github.com/pannous/wasp/blob/master/source/tests.cpp
https://github.com/pannous/wasp/blob/master/source/test_wasm.cpp
https://github.com/pannous/wasp/blob/master/source/test_Warp.cpp
https://github.com/pannous/english-script-samples/tree/master
https://github.com/pannous/Warp/tree/master/tests (old python tests)
-->
## Whole programs

The repository's `samples/` folder holds runnable programs; `wap samples/<name>.wap` runs one. A few that show
what a page of wap does:

- `crontab.wap`: reads the cron table (`exec sh "crontab -l"`) and shows it as a page, schedules in words
  ("every 10 minutes", "daily at 06:35", "at startup") and the log file in a column of its own. `wap app
  samples/system/crontab.wap` opens it in a window.
- `visualizer.wap`, `gpu_visualizer.wap`: a tune plays while its spectrum is drawn, as bars or by a GPU shader
  ([[sound]]).
- `matching.wap`: the forms of [[pattern matching|pattern-matching]] in one program.
- `form_submit.wap`, `component_totals.wap`: [[html]] pages with forms and components.
- `y_combinator.wap`: factorial and Fibonacci through the Z combinator.

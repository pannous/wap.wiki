# each

`each` is a synonym of [[for]]: `for each x in xs` is `for x in xs` ([[iteration]]).

Used as a value, `each` maps: `each [1, 2, 3] {it * 10}` is [10, 20, 30], as are `[1, 2, 3].each {it * 10}`
and `each([1, 2, 3], x => x * 10)`. As a statement it loops: `each [1, 2] {print it}`.

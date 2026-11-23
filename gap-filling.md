# gap filling

A missing argument stays an error: a local variable of the same name is not taken implicitly, so `y=2; v=3; f()` is
refused when f needs y and v.

<!-- dropped (user 2026-11-23): named arguments setting the free variables of a function's body,
`f y:= y*y+v; f(y=2,v=3) # 7`; and the questions "What is the point of providing arguments, when unbound external
symbols are resolved anyways [[?]]", "[[Bad]] [[inventions]] [[?]]" -->

A functor is a [higher order function](https://en.wikipedia.org/wiki/Higher-order_function) which takes [[code]] [[block]]s ([[closure]]s) or [[function pointer]]s as argument.

They are [evaluated](evaluation) by a call, with ().

E.g. 
<!-- dropped (interviewer OK 2026-11-23): not yet: map … on … and IF definitions (card functor-definitions)
```text
map function on list := for each l in list: function!(l)
map square on [1 2 3] == [1 4 9]

IF condition:block then:block otherwise:block?
  if(condition()) : then()
  else otherwise()
end

```
-->

<!-- dropped (user 2026-11-23): redefining if. calling [[optional]] blocks results in nop_ if empty -->

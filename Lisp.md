In an ideal world
[[wap is a better lisp]]

In Lisp to create an object like foo:{bar:3} you have to resort to ugly reader macros like `#S(foo :bar 3)` 

Wap is a modern programming language and 'post-lisp' data format, fixing the shortcomings of  
JSON (no comments, verbose quoted keys…) ,  
ECMA (breaking JS semantics) and  
[Lisp](https://github.com/google/schism) (maps second order citizens).  

<!-- dropped: lists as flat maps, `['a','b'] == {0:'a' 1:'b'}`, a universal object type as lists are in Lisp -->

What do Lisp, ECMA and Wasm have in common anyway?
Unbeknownst to many, thanks to closures and ECMA Objects, modern JavaScript is getting ever closer to the original idea of Lisp.



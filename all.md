<!-- dropped (user via the interviewer): `all files{ delete it }` as a block functor, and `all` as a destructor splicing a list; broadcasting and `...` cover them -->
All functions are automatically [[broadcasting]] on lists and pair values:
<!-- dropped: run `…` shell commands
```text
square number=number*number
square [1 2 3] == [1 4 9]

square [a:1 b:2 c:3] == [a:1 b:4 c:9]

delete file = run `rm $file.name`
delete files in ls /   # 🧐
```
-->

<!-- dropped: printf, print dispatching on a list
```text
print numbers = print "one at a time please"
print number  = printf("%d",d)

print [1 2 3] == "one at a time please"
print [1 2 3] == "1" "2" "3"
```
-->

`double all [1, 2]` maps (`[2, 4]`); `all xs are even` and `is any xs even` test every or some element.

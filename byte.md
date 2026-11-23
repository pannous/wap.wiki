# byte

A byte is nowadays standardized to 8 bit.

In [[string]]s byte length is different to [[char]] length if the string contains unicode characters.

`byte_size(t)` gives the bytes a text takes, `size(t)` and `count(t)` its characters:

```wap
byte_size("aβc")   // 4
size("aβc")        // 3
```
<!-- dropped (user 2026-11-23): `byte_size` of a list, its in-memory size -->

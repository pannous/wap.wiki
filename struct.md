# struct

`struct` and `record` are other words for [[class]]: a struct is a class whose fields are written out.

```wap
struct point{
  x:int
  y:int
}
point(1,2).y == 2
```

<!-- dropped: extendible / open structs with extra fields, GNU-style `{.field = value}` initialisation, WIT's
`variant`, `flags`, `resource`, `union` and `type x = u32` as wap syntax, passive `f{time:now}` construction -->

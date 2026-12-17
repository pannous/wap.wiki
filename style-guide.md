# Style guide  

Wap accepts many ways to write the same thing, but each has one preferred form ([[Normalization]]).  
`wap format` writes the preferred layout for you ([[cli]]).  

## Layout  

- tabs, one per nesting level  
- `name: value`, a parameter's type too: `area(width: int, height: int)`  
- every binary operator spaced: `x = a + b * 2`  
- one space after a comma, none before, none just inside `(…)` and `[…]`  
- whole words, not abbreviations: `count`, not `cnt`  
- `#` comments; `//` works too, `wap format` writes `#`  

## Names  

A function without an effect is named for what it gives: `sorted(xs)`, `substituted(t, letters)`, `layout_of(type)`.  
A function with an effect is the verb of what it does: `write(file, text)`, `print(x)`, `run(words)`. So a nested  
call reads as the value it is: `opened(substituted(written_type(said), letters), s)`, and a verb says something  
happens.  

## Commands  

wap's subcommands are words; flags only for switches (`--no-window`, `--strict`):  

```sh
wap format check app.wap     # not wap format --check app.wap
```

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

## Commands

wap's subcommands are words; flags only for switches (`--no-window`, `--strict`):

```sh
wap format check app.wap     # not wap format --check app.wap
```

# Normalization

Wap accepts many syntactic forms for the same operation, but each has a **preferred canonical form**.
When users write non-canonical forms, we gently educate them about the preferred syntax.

## Philosophy

> "There should be one obvious way to do it."

We embrace syntactic flexibility for input (making the language approachable), but guide users toward consistency.
The normalization hints are shown every time a non-canonical form is used - repetition builds habit.

## Configurable Style

If a user really prefers a specific syntax, he can adjust it. Agents should be fine reading all variants and experienced users too. The preferred approach, of course, should be to just use the default [[style guide|style-guide]].

<!-- TODO Document our wap fix mechanism and how to register  -->
<!-- TODO Update the old Rust Style Option with pure wap / data (adopt enum?) !! -->
<!-- TODO 77 pages still say Wap or Wasp and never Wap. -->

## Names

Other than syntax, the Wap language also provides many aliases to avoid surprising new users.
As in the case of syntax, one will be educated about the canonical form.

### Type Names

| Non-canonical | Canonical |
|---------------|-----------|
| Integer | int |
| i64 | int |
| f64 | float |

<!-- To do: one should also educate the user about exact/precise numbers -->

## Current Canonical Forms

### Type Casting

| Non-canonical | Canonical |
|---------------|-----------|
| `int('123')` | `'123' as int` |
| `str(42)` | `text(42)` (wap fix rewrites it, with a warning) |
| `String(x)` | `x as string` |
| `float(x)` | `x as float` |
| `char(65)` | `65 as char` |

### Variable Assignment

| Non-canonical | Canonical |
|---------------|-----------|
| `var x = 5` | `x = 5` |

A variable stays one: `var x = 5` becomes the plain assignment `x = 5`, never `let` or `:=`, because a style hint never
changes a program's meaning.

### Function Definition

| Non-canonical | Canonical |
|---------------|-----------|
| `function f(x) { x*2 }` | `f(x) := x*2` |
| `def f(x): x*2` | `f(x) := x*2` |
| `fun f(x) := x*2` | `f(x) := x*2` |

### Logical Operators

| Non-canonical | Canonical |
|---------------|-----------|
| `x && y` | `x and y` |
| `x \|\| y` | `x or y` |

`!x` is no negation in wap: write `not x`.

### Power Operator

| Non-canonical | Canonical |
|---------------|-----------|
| `x ** 2` | `x ^ 2` |

### Conditionals

| Non-canonical | Canonical |
|---------------|-----------|
| `x ? y : z` | `if x then y else z` |

### Indexing

| Non-canonical | Canonical |
|---------------|-----------|
| `s[0]` | `s#1` |
| `s.length()` | `#s` |

## Hint Modes

`--no-hints` turns the hints off (see [[cli]]).

## Hint Output Format

Hints are emitted to stderr with colored output:

```
hint: prefer `x and y` over `x && y`
      word operators are more readable
```

## Rationale

- **Consistency**: One way makes code easier to read across projects
- **Learning**: Repeated hints build muscle memory
- **Flexibility**: We still accept all forms - hints are suggestions, not errors
- **Configurable**: Teams can choose their preferred canonical forms
- **Gradual**: Users learn the canonical forms over time through gentle nudges

<!-- dropped: `let x = 5` → `x := 5` as a canonical form, and single quotes as the canonical string quote -->

<!-- the warp implementation:
The canonical forms are configurable via the `Style` struct in `src/normalize.rs`.
To change which form is preferred, modify the `Style::default()` implementation.


For example, to prefer `def f(x) {...}` over `f(x) := ...`:

## Hint Modes

Users can control hint behavior:

```rust
use wap::normalize::{set_hint_mode, HintMode};

set_hint_mode(HintMode::Off);     // disable all hints
set_hint_mode(HintMode::Once);    // show each hint only once per session
set_hint_mode(HintMode::Always);  // show every time (default)
```

Future: `@hints off/once/always` pragma in source code.

## Implementation

Hints are emitted at parse time or analysis time when non-canonical forms are detected:

- **Parser (`wasp_parser.rs`)**: Detects operator forms (`&&`, `||`, `!`, `**`, `?`, `"..."`)
- **Analyzer (`analyzer.rs`)**: Detects function keyword styles (`def`, `fn`, `fun`, `function`)
- **Emitter (`wasm_gc_emitter.rs`)**: Detects type constructor calls (`int(x)`, `str(x)`)

## Adding New Normalizations

1. Add the style enum variant to `src/normalize.rs`
2. Add the hint function to `hints` module
3. Call the hint function at the appropriate detection point
4. Update this documentation
5. Test with `cargo test -- --nocapture` to see hints

-->

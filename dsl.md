# Phrases and DSLs

A library word can take its argument three ways, a ladder from a line of text to a whole foreign program:
`phrase` (the rest of the line, raw text), `block` (wap code, run later) and `raw` (a braced block in another
language, kept verbatim).

## Phrase

A parameter typed `phrase` takes its argument unparsed, as text, so a library word can read its own little language:

```wap
once the download finishes { print "done" }
start = date 2024-06-01T12:00Z
sql select * from demo where id = 3
```

Defining one is a plain function whose parameter is a `phrase`:

```wap
date(text: phrase): Instant := …
once(event: phrase, handler: block) := …
sql(command: phrase) := database.execute(command)
```

A phrase reaches as far as any spaced call's argument, only raw: the whole rest of the phrase. Parentheses stop it:

```wap
date(2024-03-10) - date(2024-03-01)   # 9 days
```

Without the word in front the text is ordinary wap.

## Block

A parameter typed `block` takes wap code, read and checked as wap, to run later: `on Key.escape { … }` calls
`on(event, handler: block)`.

```wap
twice(action: block) := [action(), action()]
twice { "hi" }   # ["hi", "hi"]
```

One argument that mixes a phrase and a block is refused.

## Raw block

A parameter typed `raw` takes a braced block in another language, kept verbatim as text: its own operators (`&&`,
`0u`), its own comments (`//`, `/* */`) and its own lines stay as written. Braces inside its comments do not count,
and the common indentation is taken off. Inside it, `$name` is a hole that reads the wap value `name`:

```wap
shader(wgsl: raw): Shader := …
glow = shader {
  let d = distance(at.xy, $mouse);   // pixels from the pointer
  return vec4f(0.0, 0.0, 1.0 - d / 200.0, 1.0);
}
```

A shader block that defines no `fn` of its own is the body of a fragment shader, with `at` the pixel's position. The
GPU's errors point at the line of the program where the shader writes it. SQL over several lines and HTML are the
same kind:

```wap
html(page: raw): Html := …
sql(command: raw) := database.execute(command)
```

See [[argument]], [[time]], [[signal]], [[data]] and [[keyword]].

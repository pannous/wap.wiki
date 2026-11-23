# Phrases and DSLs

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

Its sibling is a `block` parameter, which takes wap code, read and checked as wap, to run later: `on Key.escape { … }`
calls `on(event, handler: block)`.

```wap
twice(action: block) := [action(), action()]
twice { "hi" }   # ["hi", "hi"]
```

One argument that mixes a phrase and a block is refused.

See [[argument]], [[time]], [[signal]], [[data]] and [[keyword]].

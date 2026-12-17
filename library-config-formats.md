# YAML, TOML and INI  

Configuration text read into maps and lists and written back: the YAML people write for configuration (parse_yaml, parse_yaml_all, to_yaml), TOML (parse_toml, to_toml), INI (parse_ini, to_ini; values stay texts).  

- **YAML**: block maps and sequences (also `- key: value` items), one-line `[flow]` and `{flow}` collections, plain, 'single' and "double" quoted scalars, `|` literal and `>` folded blocks, `#` comments, `---` between documents, and the core schema: `null` and `~` read ø, `true` and `false` a bool, numbers an int or float, anything else text. Anchors, aliases, merge keys, flow over several lines and chomping indicators are not read.  
- **TOML**: `[tables]` and `[[arrays of tables]]`, bare, quoted and dotted keys, "basic" and 'literal' strings, integers (`1_000`), floats, booleans, arrays (also over several lines) and inline tables. A date or time stays the text it is written as. Multi-line strings and hex, octal and binary integers are not read.  
- A key written twice, or a table header left open (`[server` without its `]`), is refused with the line it stands on. Writing gives block YAML and TOML tables; a text is quoted only where it would read as something else.  

```wap
use yaml
use toml
use ini
```

## Examples  

Each result was printed by running `use <module>`, the lines before the last, then `print(…)` of the last line; texts print without quotes.  

```wap
use yaml
parse_yaml "name: wap\nversion: 1.5\ntags: [lang, wasm]\n"
```
→ `{name: "wap", version: 1.5, tags: ["lang", "wasm"]}`  

```wap
use yaml
to_yaml({name: "wap", tags: ["lang", "wasm"]})
```
→  
```
name: wap
tags:
  - lang
  - wasm
```

```wap
use toml
parse_toml "title = \"demo\"\n[server]\nport = 8080\nhosts = [\"a\", \"b\"]\n"
```
→ `{title: "demo", server: {port: 8080, hosts: ["a", "b"]}}`  

```wap
use toml
to_toml({title: "demo", server: {port: 8080}})
```
→  
```
title = "demo"

[server]
port = 8080
```

```wap
use ini
parse_ini "debug = true\n[db]\nhost = localhost\nport = 5432\n"
```
→ `{debug: "true", db: {host: "localhost", port: "5432"}}`  

```wap
use ini
to_ini({db: {host: "localhost"}})
```
→  
```
[db]
host = localhost
```

Source: [lib/yaml.wap](https://github.com/pannous/wap/blob/main/lib/yaml.wap), [lib/toml.wap](https://github.com/pannous/wap/blob/main/lib/toml.wap), [lib/ini.wap](https://github.com/pannous/wap/blob/main/lib/ini.wap). Back to the [[library reference|library-reference]].  

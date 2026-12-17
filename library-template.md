# Templates (Mustache)  

Mustache templates: interpolation ({{x}} HTML-escaped, {{{x}}} raw), sections, inverted sections, comments, partials and set-delimiter.  

```wap
use template
```

## Examples  

Each result was printed by running `use <module>`, the lines before the last, then `print(…)` of the last line; texts print without quotes.  

```wap
mustache("Hello {{name}}!", {name: "Ada"})
```
→ `Hello Ada!`  

```wap
mustache("{{#items}}- {{.}}\n{{/items}}", {items: ["milk", "eggs"]})
```
→  
```
- milk
- eggs
```

```wap
items: list<text> = []
mustache("{{^items}}nothing to buy{{/items}}", {items: items})
```
→ `nothing to buy` (an empty list says its item type: a bare `[]` meeting the context is refused)  

```wap
mustache("{{x}} vs {{{x}}}", {x: "<b>"})
```
→ `&lt;b&gt; vs <b>`  

Source: [lib/template.wap](https://github.com/pannous/wap/blob/main/lib/template.wap). Back to the [[library reference|library-reference]].  

# Slugs and case conversions

ASCII folding (with a German ä → ae mode), URL slugs, snake/kebab/camel/pascal/constant case that keeps acronyms whole, word-aware truncation.

```wap
use slugs
```

## Examples

```wap
slugify("Crème Brûlée: A Recipe!")
```
→ `creme-brulee-a-recipe`

```wap
ascii_fold_german("Müller Größe")
```
→ `Mueller Groesse`

```wap
to_snake("HTTPServer")
```
→ `http_server`

```wap
to_camel("parse_url2_text")
```
→ `parseUrl2Text`

```wap
truncate_words("the quick brown fox jumps", 3)
```
→ `the quick brown…`

Source: [lib/slugs.wap](https://github.com/pannous/warp/blob/main/lib/slugs.warp). Back to the [[library reference|library-reference]].

# Unicode normalization

The normalization forms NFC, NFD, NFKC, NFKD (UAX #15) and full case folding, Unicode 15.1.

```wap
use unicode
```

## Examples

Each result was printed by running `use <module>`, the lines before the last, then `print(…)` of the last line; texts print without quotes.

```wap
nfc(text_of_codepoints([101, 769])) == "é"
```
→ `yes`

```wap
codepoint_numbers(nfd("é"))
```
→ `[101, 769]`

```wap
casefold("Straße") == casefold("STRASSE")
```
→ `yes`

```wap
nfkc("ﬁ ①")
```
→ `fi 1`

Source: [lib/unicode.wap](https://github.com/pannous/warp/blob/main/lib/unicode.warp). Back to the [[library reference|library-reference]].

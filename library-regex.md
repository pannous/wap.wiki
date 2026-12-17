# Regular expressions (regex)  

Matching, finding and replacing with regular expressions, and the capture groups of a match. One engine in plain wap  
([lib/regex.wap](https://github.com/pannous/wap/blob/main/lib/regex.wap)), the same natively and in a page: POSIX  
extended syntax (`.` `[abc]` `[^a-z]` `*` `+` `?` `{n,m}` `|` `( )` `^` `$`) with `\d \w \s \b` and non-capturing  
`(?:…)`; no look-around, no backreferences.  

```wap
use regex
```

Each result was printed by running `use regex`, the lines before the last, then `print(…)` of the last line.  

## matches, first_match, find_all, replace_all  

```wap
matches "order 66" "[0-9]+"
```
→ `yes`  

```wap
"order 66" matches "^order"
```
→ `yes`  

```wap
first_match "order 66, then 7" "[0-9]+"
```
→ `66`  

```wap
first_match "no digits" "[0-9]+"
```
→ `ø`  

```wap
find_all "a1 b22 c333" "[0-9]+"
```
→ `['1', "22", "333"]`  

```wap
replace_all "2026-11-05" "([0-9]+)-([0-9]+)-([0-9]+)" "$3.$2.$1"
```
→ `05.11.2026`  


In a replacement `$1` … `$9` (or `${1}`, `${12}` for any group) is a group, `$0` the whole match and `$$` a dollar. Inside a wap text `"${1}"` is read as  
interpolation, so write `"$1"`.  

## match_groups and find_all_groups  

`match_groups(text, pattern)`: the captured groups of the first match as a list of texts, ø when nothing matches.  
`find_all_groups(text, pattern)`: the group lists of every match.  

```wap
match_groups "v1.22" "v([0-9]+)[.]([0-9]+)"
```
→ `['1', "22"]`  

```wap
match_groups "nope" "v([0-9]+)"
```
→ `ø`  

```wap
find_all_groups "a=1, b=22" "([a-z])=([0-9]+)"
```
→ `[['a', '1'], ['b', "22"]]`  

```wap
match_groups "ab" "(a)(x)?(b)"
```
→ `['a', "", 'b']`  

```wap
line = "10.0.0.7 - - [05/Nov/2026:09:15:11 +0100] GET /api 401"
match_groups line "^([0-9.]+) .*[[]([^]]+)[]] ([A-Z]+) ([^ ]+) ([0-9]+)$"
```
→ `["10.0.0.7", "05/Nov/2026:09:15:11 +0100", "GET", "/api", "401"]`  


A group that took no part is `""`.  

See [samples/apps/log_analyzer.wap](https://github.com/pannous/samples/blob/main/apps/log_analyzer.wap).  

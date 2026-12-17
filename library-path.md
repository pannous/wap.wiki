# Paths  

File paths as text, POSIX style: join, parts, normalizing, relative paths and glob matching (*, ?, **, [abc]); nothing touches the disk.  

```wap
use path
```

## Examples  

```wap
path_join "docs" "intro.md"
```
→ `docs/intro.md`  

```wap
dirname "/usr/local/bin/wap"
```
→ `/usr/local/bin`  

```wap
stem "archive.tar.gz"
```
→ `archive.tar`  

```wap
extension "archive.tar.gz"
```
→ `.gz`  

```wap
normalize_path "a/./b/../c"
```
→ `a/c`  

```wap
relative_path "/a/b/c" "/a/d"
```
→ `../../d`  

```wap
glob_match "src/**/*.wap" "src/lib/math.wap"
```
→ `yes`  

Source: [lib/path.wap](https://github.com/pannous/wap/blob/main/lib/path.wap). Back to the [[library reference|library-reference]].  

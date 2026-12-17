# Compress  

DEFLATE (RFC 1951) and its gzip (RFC 1952) and zlib (RFC 1950) wrappers in pure wap.  

```wap
use compress
```

Every word takes text (as UTF-8) or a list of bytes and returns a list of bytes; `from_utf8` reads one as text. `compress` and `decompress` are zlib's.  

## Examples  

```wap
from_utf8(gunzip(gzip("hello")))
```
→ `hello`  

```wap
from_utf8(decompress(compress("hello")))
```
→ `hello`  

```wap
from_utf8(inflate(deflate("x")))
```
→ `x`  

```wap
decompress(compress("hello")) == to_utf8("hello")
```
→ `yes`  

```wap
adler32 "Wikipedia"
```
→ `300286872`  

Public words: `deflate`, `inflate`, `gzip`, `gunzip`, `compress`, `decompress` and `adler32`. Corrupt input raises, saying what is wrong. CRC-32 is `use hash`'s `crc32`.  

Source: [lib/compress.wap](https://github.com/pannous/wap/blob/main/lib/compress.wap). Back to the [[library reference|library-reference]].  

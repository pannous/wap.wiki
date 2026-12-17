# CSV  

CSV text (RFC 4180) as rows of texts or as maps by the header row, and back; quoted fields keep commas, quotes and line breaks; csv_text ends each line in CRLF.  

```wap
use csv
```

## Examples  

Each result was printed by running `use <module>`, the lines before the last, then `print(…)` of the last line; texts print without quotes.  

```wap
csv_rows "name,city\nAda,\"London, UK\"\nAlan,Wilmslow"
```
→ `[["name", "city"], ["Ada", "London, UK"], ["Alan", "Wilmslow"]]`  

```wap
csv_maps "name,age\nAda,36\nAlan,41"
```
→ `[{name: "Ada", age: "36"}, {name: "Alan", age: "41"}]`  

```wap
csv_text [["name", "note"], ["Ada", "says \"hi\", twice"]]
```
→  
```
name,note
Ada,"says ""hi"", twice"
```

Source: [lib/csv.wap](https://github.com/pannous/wap/blob/main/lib/csv.wap). Back to the [[library reference|library-reference]].  

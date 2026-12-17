# Tables  

Text measured as a terminal shows it (wide CJK and emoji count 2) and rows written as aligned tables: `table_text(rows, headers: […], style: box, align: right)`, the style plain (the default), box or markdown and the alignment left, right or center (a column of numbers aligns right unless align says otherwise); rows are lists or maps, whose keys are the headers.  

```wap
use tables
```

## Examples  

Each result was printed by running `use <module>`, the lines before the last, then `print(…)` of the last line; texts print without quotes.  

```wap
display_width "中文 ok"
```
→ `7`  

```wap
table_text([["Ada", 36], ["Alan", 41]], headers: ["name", "age"])
```
→  
```
name  age
----  ---
Ada    36
Alan   41
```

```wap
table_text([{name: "Ada", age: 36}, {name: "Alan", age: 41}], style: box)
```
→  
```
┌──────┬─────┐
│ name │ age │
├──────┼─────┤
│ Ada  │  36 │
│ Alan │  41 │
└──────┴─────┘
```

```wap
truncate_display "a long description" 10
```
→ `a long de…`  

Source: [lib/tables.wap](https://github.com/pannous/wap/blob/main/lib/tables.wap). Back to the [[library reference|library-reference]].  

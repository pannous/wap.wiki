# Rule

A rule gives the language a new spelling. Code that fits the rule's pattern is written as its template before the
program runs, so the new spelling means exactly what the template says.

```wap
rule thrice $a => $a * 3
thrice 2                                   // 6

rule doubly $body => { $body; $body }
doubly { hellos += ["hi"] }                // hellos is ["hi", "hi"]
```

A rule is the last resort: a spelling that a function, an operator or a class can say needs no rule
([[function]], [[operator]], [[class]]).

# Holes

In a pattern, `$name` is a hole: it takes one part of the code, and the template writes that part wherever it names
the hole. Any other word stands for itself. A hole inside a text of the template is the spelling of what it took.

```wap
rule hail $who $whom => "hi $who and $whom"
hail ann bob                               // "hi ann and bob"
```

* `$name...` takes the rest of the parts, none or more: `rule hello($names...) => "hello"` fits `hello()`.
* `$name: Number`, `$name: Text`, `$name: Symbol` take only a part of that kind.
* A pattern in round brackets keeps its operators inside: `rule ($head as $type := $body) => ($head: $type := $body)`.

Holes are written as in a [[pattern]].

# Where

A rule's pattern may end with a guard after `where`, and the rule holds only where the guard does.

A guard of one word asks something of the code: `where script` holds for the code of a program run as a script, the
one place where its last value is shown.

A guard `where $word in [one, two]` names a set of words for a hole: the rule holds for each of the words in the
hole's place. The spellings of one thing are then one rule instead of copies.

```wap
rule $word $x where $word in [fourfold, quadruple] => $x * 4
fourfold 3                                 // 12
quadruple 2                                // 8
```

wap writes its own alias spellings this way: `global`, `public`, `def` and `const` before a definition change
nothing, and one rule says so for all four.

A guard wap cannot read is refused, never left out, since a rule without its guard would hold everywhere.

See also: [[pattern]] · [[pattern-matching]] · [[operator]] · [[macro]] · [[keyword]]

A rule gives the language a new phrase: its pattern names the phrase's parts as holes, its template says what the
phrase means. See [[pattern]] for how holes are written.

## Which rule applies
Where several rules fit a phrase, the most specific one applies, whatever order they are written in: a rule with a
typed or declared hole beats one whose hole takes anything.

    rule describe $t: class => "a class"
    rule describe $t => "a word"

`describe Point` gives "a class", `describe hello` "a word".

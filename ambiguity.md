# ambiguity

wap refuses a line it can read two ways and names both readings, with the spelling for each: `a {x=1}` reads either as
`a:{x=1}` or as `[a, {x=1}]`, and the fix-it says which to write.

The cases that are decided have their pages: how far a braceless argument reaches ([[Footguns]], "Braceless argument
extent"), which operator binds first ([[precedence]]), and where a space changes the reading ([[significant-whitespace]]).

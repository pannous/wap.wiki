[Properties](Property) such as `person{name:"Joe" number:12345}` can be accessed as usual

  *  with dot syntax person.name
   * with index syntax person["name"]
   * with possessive syntax `name of person`

`a of b` is `b.a`, so a function named for what it gives reads the same way, as a noun: `square of 3` is
`3.square`, `square(3)`, 9. `effects of f` and `length of t` are read the same way.


A key computed at run time reads a class value's field, as an any:
    class Person { name: text; number: int }
    field = "name"
    Person("Joe", 12345)[field]    # "Joe"

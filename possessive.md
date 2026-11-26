[Properties](Property) such as `person{name:"Joe" number:12345}` can be accessed as usual

  *  with dot syntax person.name
   * with index syntax person["name"]
   * with possessive syntax `name of person`


A key computed at run time reads a class value's field, as an any:
    class Person { name: text; number: int }
    field = "name"
    Person("Joe", 12345)[field]    # "Joe"

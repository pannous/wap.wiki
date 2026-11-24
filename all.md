The [[all]] keyword takes a [[block]] making it a [[functor]] similar to [[map]]:
`all files{ delete it }`

If no block is given, then

The `all` keyword is a destructor, splicing a list into its items.

It is usually not needed: 

All functions are automatically [[broadcasting]] on lists and pair values:

In some cases the destructor `all` can differentiate between function signatures:

`double all [1, 2]` maps (`[2, 4]`); `all xs are even` and `is any xs even` test every or some element.

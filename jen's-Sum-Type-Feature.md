## Sum types are primarily used in jen for allowing functions to take on different types for a given variable.

## Sum Types with List Expressions

Normally in jen, declaring a variable of:
``` x := [1, 2, 3] ```

Calls on jen's type inference for lists to evaluate it as a ```list number``` type.

But what about defining list expressions of differing types? 

jen's lists are homogeneous. ``` x := [1, 2, 'three'] ``` would normally error out. But there is a way around this, using jen's sum type!

For example, assume the following code snippet in jen:
```
 type numstring : number | string
 x := [1, 2, 'three'] ; does not error out!
```

Technically, x is still a homogeneous list! It is a list of numstring. What happens behind the scene is:
1. At compile time, when type inference is performed on the list expression, the compiler iterates through each expression in the list.
2. It builds an approximate type, taking note of each expression in the list. If there is only a single basic type in the list, then that is pretty trivial to decide a type.
3. However, if it begins to see different types in the array, it remembers all the different types it sees.

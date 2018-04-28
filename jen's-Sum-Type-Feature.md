### Sum Types with List Expressions

Normally in jen, declaring a variable of:
``` x := [1, 2, 3] ```

... calls on jen's type inference for lists to evaluate it as a ```list number``` type.

But what about defining list expressions of differing types? 

jen's lists are homogeneous. ``` x := [1, 2, 'three'] ``` would normally error out. But there is a way around this, using jen's sum type!

For example, assume the following code snippet in jen:
```
 type numstring : number | string
 x := [1, 2, 'three'] ; does not error out!
```

Technically, x is still a homogeneous list! It is a list of numstrings. What happens behind the scene is:
1. At compile time, when type inference is performed on the list expression, the compiler iterates through each expression in the list.
2. It builds an approximate type, taking note of each expression in the list. If there is only a single basic type in the list, then that is pretty trivial to decide a type.
3. However, if it begins to see different types in the array, it remembers all the different types it sees.
4. Time for some research! If the list only used a single basic type then it is a list of that type. E.g.: ``` list string``` 
5. If it is not a single basic type, then it is time to search through context. It searches through context for a compatible sum type. If one is found, great! It is now a list of that type. There are some caveats to sum type lists, they are noted in another entry in the wiki!
6. If we did not find any matches at all, we error out. There is an invalid typed list expression.

```
test := {x: 1, y: 'hello'}

someString: {x: number, y: string}, number -> string
someString(a, b):
  return a.y

someString(test)
```

- Specifically looking within the record type at function declaration. 
- Function declaration gets analyzed, and the individual types get converted into actual type objects that can be type checked.


- Function call, now we have to type check the parameters. Normally, w
```
; jen-lang
x := err

if x == err:
    print(err)

```


- At the top level of a jen program define variables that are stand ins for the error literal values.

```
# python target code
ok = 'ok'
err = 'err'

x_1 = err
if x_1 == err:
    print(err)
```



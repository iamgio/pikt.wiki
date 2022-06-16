Pikt handles conditions the traditional way via `if` ![](https://i.imgur.com/syosLpP.png) / `else` ![](https://i.imgur.com/jPF6hdP.png) / `else if` ![](https://i.imgur.com/hBZkbYH.png) statements. Syntax:

```
if <condition> <block>
else if <condition> <block>
else <block>
```

Where `<condition>` can be any kind of expression.
If it is a boolean expression, the condition is `true` only if the boolean is `true`. Otherwise the condition is `true` if the given expression is not `null`, but we will learn about nullable values later.

`<block>` contains the code to be executed if the condition is satisfied.  
It can be either a single action, such as a print, a function call or a variable update, or a more complex block. In that case, it has to be surrounded by `lambda.open` ![](https://via.placeholder.com/16/C832C8/000000.png?text=+) and `lambda.close` ![](https://via.placeholder.com/16/802080/000000.png?text=+), as shown in the [for-each guide](https://github.com/iAmGio/pikt/wiki/Lists-&-loops#for-each).

### Example

Pseudocode:
```js
if (true) {
    print("OK")
} else {
    print("NO")
}
```

Pikt (remember that `true` is represented by `bool.true` ![](https://via.placeholder.com/16/32C832/000000.png?text=+)):

![](https://i.imgur.com/fhOtwvk.png)

But, since `print` is a single action, we can remove `lambda.open` ![](https://via.placeholder.com/16/C832C8/000000.png?text=+) and `lambda.close` ![](https://via.placeholder.com/16/802080/000000.png?text=+) in order to make it look more compact:

![](https://i.imgur.com/oombu8l.png)

## Logical and relational operators
Pikt offers a standard set of logical and relational operators to build boolean expressions:
- ![](https://via.placeholder.com/16/96C800/000000.png?text=+) `op.and` (`&&`)
- ![](https://via.placeholder.com/16/C85000/000000.png?text=+) `op.or` (`||`)
- ![](https://via.placeholder.com/16/00C8C8/000000.png?text=+) `op.equality` (`==`)
- ![](https://via.placeholder.com/16/004646/000000.png?text=+) `op.inequality` (`!=`)
- ![](https://via.placeholder.com/16/C800C8/000000.png?text=+) `op.greater` (`>`)
- ![](https://via.placeholder.com/16/B400C8/000000.png?text=+) `op.greater_or_equals` (`>=`)
- ![](https://via.placeholder.com/16/6400C8/000000.png?text=+) `op.less` (`<`)
- ![](https://via.placeholder.com/16/5000C8/000000.png?text=+) `op.less_or_equals` (`>=`)

Like many programming languages, operators must be put between two values.

### Example

Pseudocode:
```js
var my_var = 1
if (my_var == 1) {
    print("OK")
} else if (true && false) {
    print("NO")
}
```

Pikt (remember that `false` is represented by `bool.false` ![](https://via.placeholder.com/16/C83232/000000.png?text=+)):

![](https://i.imgur.com/6EJWLIv.png)
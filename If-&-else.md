Pikt handles conditions the traditional way via `if` ![](https://i.imgur.com/syosLpP.png) / `else` ![](https://i.imgur.com/jPF6hdP.png) / `else if` ![](https://i.imgur.com/hBZkbYH.png) statements. Syntax:

```
if <condition> <block>
else if <condition> <block>
else <block>
```

Where `<condition>` can be any kind of expression.
If it is a boolean expression, the condition is `true` only if the boolean is `true`. Otherwise the condition is `true` if the given expression is not `null`, but we will learn about nullable values later.

`<block>` contains the code to be executed if the condition is satisfied.  
It can be either a single action, such as a print, a function call or a variable update, or a more complex block. In that case, it has to be surrounded by `lambda.open` ![](https://via.placeholder.com/16/C832C8/000000?text=+) and `lambda.close` ![](https://via.placeholder.com/16/802080/000000?text=+), as shown in the [for-each guide](https://github.com/iAmGio/pikt/wiki/Lists-&-loops#for-each).

### Example

Pseudocode:
```js
if(true) {
    print("OK")
} else {
    print("NO")
}
```

Pikt:

![](https://i.imgur.com/fhOtwvk.png)

But, since `print` is a single action, we can remove `lambda.open` ![](https://via.placeholder.com/16/C832C8/000000?text=+) and `lambda.close` ![](https://via.placeholder.com/16/802080/000000?text=+) in order to make it look more compact:

![](https://i.imgur.com/oombu8l.png)

## Logical operators
WIP...
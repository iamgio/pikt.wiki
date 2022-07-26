In Pikt, functions are essentially variables, with a block as their value, which starts with `lambda.open` ![](https://via.placeholder.com/16/C832C8/000000.png?text=+), ends with `lambda.close` ![](https://via.placeholder.com/16/802080/000000.png?text=+) and contains the instructions that should be executed.

This is what an empty function looks like:

![](https://i.imgur.com/TGSe6IP.png)

Now let's make the function print ![](https://via.placeholder.com/16/FF65FF/000000.png?text=+) "ABC", and then call it via `funcall` ![](https://via.placeholder.com/16/FF00FF/000000.png?text=+).

![](https://i.imgur.com/Zid1ZYS.png)

The output is `ABC` as expected.

## Arguments

Every pixel between `lambda.open` ![](https://via.placeholder.com/16/C832C8/000000.png?text=+) and the first instruction of the block is read as a function argument.  
Let's try editing the previous function so that the printed value comes from an argument ![](https://via.placeholder.com/16/FF9630.png/000000.png?text=+):

![](https://i.imgur.com/0BmonkM.png)

Now let's call the function with "ABC" as a parameter.  
Keep in mind that each parameter is a single pixel, therefore we must store "ABC" into a temporary variable ![](https://via.placeholder.com/16/00B566/000000.png?text=+):

![](https://i.imgur.com/808ShnV.png)

## Return value
Functions can return values. To do so, store the value to a variable and then use a `return` ![](https://via.placeholder.com/16/966400/000000.png?text=+) on it.

Pseudocode:
```js
function func() {
    var value = "ABC"
    return value
}

print(func())
```

Pikt:

![](https://i.imgur.com/i1FbZby.png)

A `return` statement can also come without any value if the function does not expect a returned value.
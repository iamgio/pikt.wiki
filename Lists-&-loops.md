Lists are a way to collect elements into a single place. In Pikt, an empty list can be created by calling the `listOf(items...)` ![](https://via.placeholder.com/16/DCFF64/000000.png?text=+) function:

![](https://i.imgur.com/mr1Q0ZV.png)

Now this blue ![](https://via.placeholder.com/16/3851F5/000000.png?text=+) variable holds a list with zero elements. Additional initial elements can be passed as arguments.  
In the following example the list contains a 0 and a 1:

![](https://i.imgur.com/VTWFS0b.png)

## Add/remove

New elements can be added later by calling the `addToList(list, items...)` ![](https://via.placeholder.com/16/C5E55A/000000.png?text=+) function (keep in mind that the magenta pixel in the bottom left corner is a `funcall` ![](https://via.placeholder.com/16/FF00FF/000000.png?text=+)):

![](https://i.imgur.com/vN59ynd.png)

The inverse is given by `removeFromList(list, items...)` ![](https://via.placeholder.com/16/AFCC50/000000.png?text=+).

## Get/set

The content of a list (or string) in a certain position can be accessed via the `dot` ![](https://via.placeholder.com/16/00B000/000000.png?text=+) operator using the `<list> dot <index>` syntax, where `index` is a number, either directly used or stored in a variable.

The following example stores the first element of the list (index 0 ![](https://via.placeholder.com/16/303030/000000.png?text=+)) to a variable ![](https://via.placeholder.com/16/FFBA00/000000.png?text=+):

![](https://i.imgur.com/XgoPHPu.png)

On the other hand, here we set the first element (previously 0 ![](https://via.placeholder.com/16/D74BFF/000000.png?text=+)) to 1 ![](https://via.placeholder.com/16/8636FF/000000.png?text=+):

![](https://i.imgur.com/cvZgEBN.png)

> See _[Accessing fields](https://github.com/iAmGio/pikt/wiki/Structs#accessing-fields)_ for further information about the `dot` operator.

## Range
The `range(start, end)` ![](https://via.placeholder.com/16/C5F22D/000000.png?text=+) function can be really handy, especially when working with for loops, as it generates a list of integers from `start` up to (or down to) `end`, both inclusive.  
In this example `start` is 0 and `end` is 10, so that `[0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10]` is generated.


![](https://i.imgur.com/IFhhdrV.png)

## For-each
For-each ![](https://via.placeholder.com/16/A0FF00/000000.png?text=+) is the only type of loop supported by the language. Its syntax is:  
`foreach <list> <block>`, where `<block>` is a block of code with an optional argument, that starts with `lambda.open` ![](https://via.placeholder.com/16/C832C8/000000.png?text=+) and ends with `lambda.close` ![](https://via.placeholder.com/16/802080/000000.png?text=+).

The following piece of code prints each element of a list:  
```
foreach <list> lambda.open <argument>
    print <argument>
lambda.close
```

Given that the list is the blue ![](https://via.placeholder.com/16/3851F5/000000.png?text=+) one from the _Range_ example, this is is what the previous pseudocode looks like in Pikt:

![](https://i.imgur.com/zs2jd5V.png)

The orange ![](https://via.placeholder.com/16/F19B38/000000.png?text=+) pixel is our argument, which goes from 0 to 10 (the contents of the list), and gets printed out.

## Break
A `break` can be performed on loops by putting two `return` ![](https://via.placeholder.com/16/966400/000000.png?text=+) statements one next to another. This will exit the loop.  
From the previous example:

![](https://i.imgur.com/uwEslnU.png)

This will print only the first element in the list before breaking the for-each loop. A `break` can be inserted inside nested blocks, such as `if`.
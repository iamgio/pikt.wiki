Lists are a way to collect elements into a single place. In Pikt, an empty list can be created by calling the `std.listOf` function:

![](https://i.imgur.com/mr1Q0ZV.png)

Now this blue variable holds a list with zero elements. Additional initial elements can be passed as arguments.  
In the following example the list contains a 0 and a 1:

![](https://i.imgur.com/VTWFS0b.png)

New elements can be added later by calling the `std.addToList(list, items...)` function (keep in mind that the magenta pixel in the bottom left corner is a `funcall`):

![](https://i.imgur.com/vN59ynd.png)

The inverse is given by `std.removeFromList(list, items...)`.

## Range
The `std.range(start, end)` function can be really handy, especially when working with for loops, as it generates a list of integers from `start` up to (or down to) `end`, both inclusive.  
In this example `start` is 0 and `end` is 10, so that `[0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10]` is generated.


![](https://i.imgur.com/IFhhdrV.png)
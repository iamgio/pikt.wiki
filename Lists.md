Lists are a way to collect elements into a single place. In Pikt, an empty list can be created by calling the `std.listOf` function:

![](https://i.imgur.com/mr1Q0ZV.png)

Now this blue variable holds a list with zero elements. Additional initial elements can be passed as arguments.  
In the following example the list contains a 0 and a 1:

![](https://i.imgur.com/VTWFS0b.png)

New elements can be added later by calling the `std.addToList(list, items...)` function (keep in mind that the magenta pixel in the bottom left corner is a `funcall`):

![](https://i.imgur.com/vN59ynd.png)

The inverse is given by `std.removeFromList(list, items...)`.
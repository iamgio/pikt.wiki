![Tree](https://i.imgur.com/aKg4I59.png)

This funny sample prints _"A tree!"_ out of a... tree.  
[Here](https://github.com/iAmGio/pikt/blob/master/src/test/resources/schemes/tree.properties) you can find the color scheme used. Without it, obtained via the `-standardize` command, it would look like this:

![Tree-1](https://i.imgur.com/0iRR0ZJ.png)

That can be compacted as:

![Tree-2](https://i.imgur.com/hnNStnc.png)

Which is extremely similar to the [Hello world](https://github.com/iAmGio/pikt/wiki/Hello-world) example: the red pixel defines a variable whose ID is that desaturated pixel next to it, and value is _"A tree!"_ built by grayscale pixels. The darker magenta pixel calls a function, which happens to be `print` because of the lighter magenta pixel next, whose argument is the variable we had defined earlier.

> Note that this example uses the `print` function, while since 25/06/2021 it is suggested to use the Print statement.
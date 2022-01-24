![Fibonacci](https://i.imgur.com/7mUkMm1.png)

This sample prints the first 20 numbers of the Fibonacci sequence and relies on a custom scheme. Its behavior looks unclear, so let's run the `-standardize` command to adapt it to the default color scheme:

![Fib-Standardized](https://i.imgur.com/JoTBMZn.png)

It is still confusing, but decompacting it into blocks via `-decompact` leads us to this:

![Fib-1](https://i.imgur.com/4PpeZrf.png)

> **Tip**: `-standardecompact` runs `-standardized` and `-decompact` at the same time.

It's better, now let's change variables colors to help us distinguish them:

![Fib-2](https://i.imgur.com/ghaeYJA.png)

At this point, its explanation is simple:

![Fib-explanation](https://i.imgur.com/GZNw5oN.png)

> Since 19/06/2021 `variable.define` is included in `variable.set`. The scheme was updated so that `variable.set` includes both colors.
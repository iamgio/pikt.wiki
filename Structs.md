Structs are a nice and tidy way to store data.
They can be declared by using `struct` ![](https://via.placeholder.com/16/FFAF00/000000.png?text=+), followed by the ID/name of your structure. Every pixel that comes after that is a struct argument (or field, if you are familiar with OOP).

In this example we declare a struct identified by a blue pixel ![](https://via.placeholder.com/16/3600ff/000000.png?text=+) with two fields ![](https://via.placeholder.com/16/30ff00/000000.png?text=+) ![](https://via.placeholder.com/16/ff6c00/000000.png?text=+).

![](https://i.imgur.com/cGO2TLa.png)

Once a struct is declared, we can initialize it and store it into a variable by just passing the struct name as the value of the variable:

![](https://i.imgur.com/r0Igw9x.png)

Now the variable ![](https://via.placeholder.com/16/72f0ff/000000.png?text=+) is linked to the struct we defined earlier, and all of its fields have their value set to `0`.

## Accessing fields
Fields in a struct variable can be accessed and updated by the use of the dot operator `op.dot` ![](https://via.placeholder.com/16/00B000/000000.png?text=+) which works just as a regular dot from most programming languages.

The following expression accesses the green field ![](https://via.placeholder.com/16/30ff00/000000.png?text=+) from the variable we had initialized before. If we printed out its content, it would print `0`, as previously said.

![](https://i.imgur.com/IkrWwUd.png)

On the other hand, if you want to change a field's value, you can simply see the whole 'struct ![](https://via.placeholder.com/16/72f0ff/000000.png?text=+) _dot_ ![](https://via.placeholder.com/16/00B000/000000.png?text=+) field ![](https://via.placeholder.com/16/30ff00/000000.png?text=+)' expression as a single variable, so that you can use `variable.set` ![](https://via.placeholder.com/16/FF0000/000000.png?text=+) on it:

![](https://i.imgur.com/nSAOZfA.png)

Here the green field ![](https://via.placeholder.com/16/30ff00/000000.png?text=+) gets updated, so that its stored value is "A" ![](https://via.placeholder.com/16/414141/000000.png?text=+).
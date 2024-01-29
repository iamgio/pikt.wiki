![Reverser](https://user-images.githubusercontent.com/16124324/174400931-f6c1cfc8-5203-4a60-ba8e-86d08ecfe85b.png)


This sample reverses the string _"Reversed"_ and prints it out.  
[Here](https://github.com/iAmGio/pikt/blob/master/core/src/test/resources/schemes/reverse.properties) you can find the color scheme used. Without it, obtained via the `standardize` command (plus some manual recoloring), it would look like this:

![Standardized](https://user-images.githubusercontent.com/16124324/174401179-6ef10f62-2828-42cc-8528-9f1920ee4d7f.png)

Which can be decompacted into:

![Decompacted](https://user-images.githubusercontent.com/16124324/174402688-d6018577-f0e8-45ab-8e65-c53ac9f2de25.png)

**Line by line explanation:** 

1. "_Reversed_" is saved into a variable ![](https://via.placeholder.com/16/ff7979/000000.png?text=+).


2. An empty string (final output) is saved into another variable ![](https://via.placeholder.com/16/ffd674/000000.png?text=+). The black ![](https://via.placeholder.com/16/000000/000000.png?text=+) pixel is a non-displayed character that forces a string initialization.


3. A for-each ![](https://via.placeholder.com/16/a0ff00/000000.png?text=+) is used on our string ![](https://via.placeholder.com/16/ff7979/000000.png?text=+) which is read character by character.


4. A `lambda.open` ![](https://via.placeholder.com/16/c832c8/000000.png?text=+) opens the sub-block and takes an argument ![](https://via.placeholder.com/16/64e0d6/000000.png?text=+) (the character of the string which is being read).


5. The output variable ![](https://via.placeholder.com/16/ffd674/000000.png?text=+) gets updated: its new value is: current char ![](https://via.placeholder.com/16/64e0d6/000000.png?text=+) + output value ![](https://via.placeholder.com/16/ffd674/000000.png?text=+).  
Again, the black pixel ![](https://via.placeholder.com/16/000000/000000.png?text=+) is used to force string concatenation between the values.


6. `lambda.close` ![](https://via.placeholder.com/16/802080/000000.png?text=+) closes the for-each block.


7. Print ![](https://via.placeholder.com/16/ff65ff/000000.png?text=+) is called on the output value ![](https://via.placeholder.com/16/ffd674/000000.png?text=+). `desreveR` is the output.
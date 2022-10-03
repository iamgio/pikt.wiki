This page will guide you through downloading, installing and using Pikt.

# Download

...the [Pikt archive](https://nightly.link/iAmGio/pikt/workflows/maven/master/pikt.zip) and extract its content anywhere.  
The archive contains:

| **File name**                   | **Description**                                                                                                  |
|---------------------------------|------------------------------------------------------------------------------------------------------------------|
| `pikt.jar`                      | The main executable                                                                                              |
| `colors.properties`             | The [default color scheme](https://github.com/iamgio/pikt/blob/master/core/src/main/resources/colors.properties) |
| `colors.png`                    | The default color scheme as a visual [palette image](Exporting-schemes)                                                               |
| `kotlin-compiler-[version].zip` | The Kotlin compiler needed to compile/interpret sources                                                          |
| `lib`                           | External libraries, including the stdlib                                                                         |

# Unzip

...the Kotlin compiler anywhere to extract the `kotlinc` folder.

# Create
...a very small (e.g. 5x5 pixels) white image with any editor you like and save it as a PNG file.  
I personally use Photoshop, but any pixel art editor will be fine.  
The [Piskel](https://www.piskelapp.com) web app is also a good choice.

# Test
...if everything is set: run  
`java -Dsource=<your_image.png> -Dcolors=colors -Dtargets=jvm -Djvmcompiler=<path_to_kotlinc>/bin/kotlinc -jar pikt.jar`  
This should compile a JAR executable into the `out/` folder that will do nothing since your source image is empty.  

> Note: append `.bat` to the `-Djvmcompiler` property if you are on Windows.  

> `-Dcolors` points to the `.properties` color scheme that your program uses, which is the default one in this case.

<br>

On-the-fly interpretation is also available:  
`java -Dsource=<your_image.png> -Dcolors=colors -Djvmcompiler=<path_to_kotlinc>/bin/kotlinc -jar pikt.jar -interpret`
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
| `lib`                           | External libraries, including the stdlib
| `helloworld.png`                | A ready-to-use _Hello world!_ Pikt source

# Unzip

...the Kotlin compiler anywhere to extract the `kotlinc` folder.

# Test
...if everything is set: run  
`java -Dsource=helloworld.png -Dcolors=colors -Dtargets=jvm -Djvmcompiler=<path_to_kotlinc>/bin/kotlinc -jar pikt.jar`  
This should compile a JAR executable into the `out/` folder that prints _Hello world!_.  

> Note: append `.bat` to the `-Djvmcompiler` property if you are on Windows.  

> `-Dcolors` points to the `.properties` color scheme that your program uses, which is the default one in this case.

<br>

On-the-fly interpretation is also available via `-interpret`:  
`java -Dsource=helloworld.png -Dcolors=colors -Djvmcompiler=<path_to_kotlinc>/bin/kotlinc -jar pikt.jar -interpret`

# Play
...with your code and learn features from this wiki.  
I personally use Photoshop to edit sources, but any pixel art editor will be fine.  
The [Piskel](https://www.piskelapp.com) web app is also a good choice.

<br>

> **[How does the _Hello world!_ example work?](https://github.com/iamgio/pikt/wiki/Hello-world)**
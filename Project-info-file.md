If you're planning on compiling a specific image often, it might be handy to save the project details somewhere.
Project info files are simple, optional, YAML configurations that contain the properties and commands that should be passed to the compiler.

This is what an [example file](https://github.com/iAmGio/pikt/blob/master/core/src/test/resources/example-project.yml) looks like:
```yml
properties:
  - source: source.png
  - output: out
  - colors: colors
  - targets: jvm
  - jvmcompiler: path/to/kotlinc

commands:
  - nocompile
  - printoutput
  - interpret
  - imageoutput: path
```

In short, `properties` contains all the parameters that are passed with the `-D` prefix, while `commands` feature all the supported arguments. Additional properties and arguments passed by command-line override these settings.

A project file is loaded by Pikt by passing the `-Dproject="my_file"` (without the `.yml` extension).
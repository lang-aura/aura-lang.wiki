## Stdlib Modules
Modules from the Aura standard library are imported with a path following the template: `aura/<module_name>`. For example, Aura programs can import the `io` module via: `import aura/io`. From there, the program can call functions from the `io` module by separating `io` and the function's name with a dot. For example:
```
import aura/io

io.println("Hello world")
```

## Local modules
When importing a local module located in the same project, the import path is the file directory path between the project's `src` directory (inclusive) and the module's parent directory (inclusive, unless the module's parent directory is `src`). To that import path, the module's name is appended.

#### Importing module `tmp` in `tmp.aura` located in `src` directory
```
import tmp
```
#### Importing module `tmp` in `tmp.aura` located in `src/x/y/z` directory
```
import x/y/z/tmp
```
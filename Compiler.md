# Compiler Manual

This page provides a comprehensive guide to the Rune compiler CLI. The compiler is designed to be fast and modular, offering various output stages from Intermediate Representation (IR) to final binaries.

## Usage

To use the Rune compiler, use the following syntax in your terminal:

```console
$ rune <command> [file] [options]
```

### Commands

```console
Usage: rune <command> [file] [options]

Commands:
  help           Show this help message
  build [file]   Compile the given source file
  run   [file]   Show the IR of the given source file

Options:
  -o, --output <file>   Specify the output file for compilation
  -c                    Compile to object file
  -S                    Compile to assembly code
  -shared               Build a shared library (.so)
  -static-lib           Build a static library (.a)
  -L<path>              Add library search path
  -l<name>              Link with library
```

---

## Linking the Standard Library

By default the compiler does not link the standard library to keep binaries as lightweight as possible. To use the features documented in the [Standard Library](./Standard) module, you **must** explicitly pass the link flag:

```console
$ rune build <file.ru> -lstd -o <output>
```

### Library Search Paths

The Rune compiler automatically searches for libraries in the following locations (in order):
<br>
- `/usr/local/lib`
- `/usr/lib`
- `~/.local/lib` (User-specific local path)
- `./lib/std` (Local project path)
<br>
> [!TIP]
> You can specify library path with the `-L` flag !
<br>
```console
rune build <file.ru> -L/custom/path/to/libs -lstd
```

---

## Common Example

### Simple compilation

Compile a single file into an executable

```console
$ rune build main.ru
./a.out
```

### Compile with Standard Library

Compile a single file that uses the `std` library

```console
$ rune build main.ru -lstd -o app
./app
```

### Debugging Intermediate Representation

View the compiler's IR output for a specific file:

```console
$ rune run main.ru
# output in STDOUT
```

### Creating a Shared Library

Compile a module into a shared object for use in other projects:

```console
$ rune build module.ru -shared -o libmodule.so
libmodule.so
```

### Compiling to Assembly

Inspect the generated assembly code to verify low-level optimizations:

```console
$ rune build file.ru -S
file.asm
```

---

> [!IMPORTANT]
> For issues or bug reports, regarding the compiler, please open an [issue](https://github.com/rune-prog-lang/glados/issues/new) on the GitHub repository.


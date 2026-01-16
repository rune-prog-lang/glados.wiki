# Compiler Manual

This page provides a comprehensive guide to the Rune compiler CLI. The compiler is designed to be fast and modular, offering various output stages from Intermediate Representation (IR) to final binaries.

---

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

- `/usr/local/lib`
- `/usr/lib`
- `~/.local/lib` (User-specific local path)
- `./lib/std` (Local project path)

> [!TIP]
> You can specify library path with the `-L` flag !

```console
rune build <file.ru> -L/custom/path/to/libs -lstd
```

# Install

Packages for [Rune releases](https://github.com/rune-prog-lang/glados/releases) are available on GitHub.
This page gives an overview of available installation methods.

Rune is for now only compatible with `x86-64` architectures.

---

## Linux - Install from release

Install via `curl`:

```console
$ curl -L https://github.com/rune-prog-lang/glados/releases/download/v0.11.0/rune-linux -o rune && chmod +x rune
  % Total    % Received % Xferd  Average Speed  Time    Time    Time   Current
                                 Dload  Upload  Total   Spent   Left   Speed
  0      0   0      0   0      0      0      0                              0
100  7.62M 100  7.62M   0      0 12.12M      0                              0
```

## Linux - Build from source

The Rune compiler is not yet self-hosted. It is built in `Haskell`. In order to build from source, you will need the following packages:
- **Makefile:** the project builder
- **Stack:** to build dependencies and haskell compiler

Clone the repository:
```console
$ git clone https://github.com/rune-prog-lang/glados
Cloning into 'glados'...
remote: Enumerating objects: 10819, done.
remote: Counting objects: 100% (2873/2873), done.
remote: Compressing objects: 100% (914/914), done.
remote: Total 10819 (delta 2194), reused 2078 (delta 1950), pack-reused 7946 (from 3)
Receiving objects: 100% (10819/10819), 1.94 MiB | 4.38 MiB/s, done.
Resolving deltas: 100% (7526/7526), done.
```

Go to the repository root
```console
$ cd glados
```

Build the compiler and the standard library
```console
$ make && make lib
```

Try to run the compiler:

```console
$ rune help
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

All done !
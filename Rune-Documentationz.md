# Welcome to Rune documentation

**Rune** is a mid-level programming language designed to bridge the gap between *high-level* productivity and *low-level* performance.

## Why Rune?

Most languages force a choice:
- **High level:** great abstraction (Python, Ruby), but often hidden costs, garbage collection pauses, heavy runtime.
- **Low-level:** absolute control (C, Zig), but often verbose, error-prone and lacking of modern abstractions.

## Getting started

First, let's make sure to [install the compiler](./install) so that we may try all the examples listed in this wiki.

Once installed, the Rune compiler should be available as `rune` command.

## Rune usage

Now, if we want to list all the options given by the compiler, we may run `rune help` program:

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

More details about using the compiler can be found on our [compiler manual](./compiler)

## Hello Rune

The following example is the classic Hello World. In Rune it looks like this:

```ru
somewhere { def show(value: string) -> i32; }

def main() -> null
{
    show("Hello World!\n);
}
```

We may run our example like this:

```console
$ rune build hello_world.ru -lstd
./a.out
Hello World!
```

> [!NOTE]
> You need to define a `main` function for the program routine.

Next you might want to start the [Introduction Tour](./introduction) to get acquainted with the language.
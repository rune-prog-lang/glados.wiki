# Functions

## General Syntax

Functions are defined using the `def` keyword. Parameters require explicit types, and the return type is specified after the `->` arrow.

```ru
def add(a: i32, b: i32) -> i32
{
    a + b
}
```

---

## Function overloading

Rune allows multiple function to share the same name, provided their parameter signatures are different. The compiler resolves the correct function to call at compile-time, ensuring zero runtime overhead.

```ru
def mul(a: f32, b: f32) -> f32
{
    return a * b;
}

def mul(a: u32, b: u32) -> u32
{
    return a * b;
}
```

---

## Failing Functions (`~>`)

A core feature of Rune's error management is the fallible function. If a function can return an `error`, it **must** use the **fallible arrow**`~>` instead of the standard `->`.

The functions can return a valid value or an error state, triggered by the `error()` function.
<br>

```ts
def find_item(id: i32) ~> string
{
    if id == 1 {
        "sword";
    }
    error("item not found\n");
}

def main() -> null
{
    // the '?' operator unwraps the  value or propagates the error
    item = find_item(1)?;
}
```

---

## Variadic Functions (`...any`)

Rune supports functions that accept a variable number of arguments using the `...any` or `...&any` (variadic references) syntax. This is particularly useful for formatting and logging.

```ts
def show(args: ...any) -> i32
{
    printed = 0;

    for arg in args {
        printed += show(arg);
    }
    printed
}

def main() -> i32
{
    show("Result: ", 42, ' ', true, '\n')
}
```

---

## External Functions (FFI)

To interact with the operating system or C libraries, Rune uses the `somewhere` block. Functions marked with `extern` inform the compiler that the implementation exists in an external linked library (like `libc`).

```ts
somewhere
{
    // declaration of external C functions
    extern def printf(format: string, args: ...any) -> i32;
    extern def malloc(size: u64) -> *any;
    extern def free(ptr: *any) -> null;
    
    // forward declaration of Rune functions from other files
    def length(s: string) -> u64;
}
```

---

## Exporting Functions

By default, functions are private to their module. To make a function accessible from other files, use the `export` keyword.

```ru
export def public_api() -> bool
{
    true
}
```

---

Next: [Type Cast](./Type_Cast)
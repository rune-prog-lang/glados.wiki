# Language Introduction

This course is targeted at novice Rune programmers and conveys a basic understanding of the language's core concepts. Prior programming experience is recommended, but not required. This course can help you learn your first programming language.

---

## Variables

To store a value and re-use it later, it can be assigned to a variable.

For example, if you wan to say "Hello Rune!" three times, you don't need to repeat the same string multiple times. Instead, you can assign it to a variable and re-use it:

```ru
somewhere { def show(value: string) -> i32 }

def main() -> null
{
    message = "Hello, Rune!\n";

    show(message);
    show(message);
    show(message);
}
```

This program shows the string `Hello, Rune!\n"` three times to the standard output, each followed by a line break.
<br>
The name of a variable can start lowercase or UPPERCASE but must only contains [Unicode](https://en.wikipedia.org/wiki/Unicode) letter (or an underscore).
<br>
As a typical convention, upper-case letters are avoided and names are written in [snake_case](https://en.wikipedia.org/wiki/Snake_case).

> [!NOTE]
> The kind of variable this lesson discusses is called *local variables*. Other kinds will be introduced later.

## Type

The type of a variable is automatically inferred by the compiler. In the above example, it's `string`.
You can also **force** a variable type:

```ru
message1: string = "Hello, Rune!\n";
message2: *char  = "Hello, Rune!\n";
```

## Reassigning a Value

A variable can be reassigned with a different value:

```ru
somewhere { def show(value: i32) -> i32; }

def main() -> null
{
    a: i32 = 69;

    show(a);

    a = 42;

    show(a);
}
```

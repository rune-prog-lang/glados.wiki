# Language Introduction

This course is targeted at novice Rune programmers and conveys a basic understanding of the language's core concepts. Prior programming experience is recommended, but not required. This course can help you learn your first programming language.

---

## Statements

In Rune, the distinction between **statements** and **expressions** is designed for both clarity and conciseness, drawing inspiration from modern expression-based language while retaining C-style structure.

### Semicolons and Separators

The semicolon `;` acts as a statement separator. While Rune's compiler is smart enough to infer the end of a statement in many contexts, using `;` allows you to sequence multiple operations on a single line or clarify complex logic blocks.

```ts
x = 10; y = 20; // multiple statements on one line
show(x + y);    // semicolon as a terminator
```

### Implicit vs. Explicit Returns

Rune follows the "last expression is the value" philosophy. In any function or block, if the final line does not end with a semicolon, it is treated as the **implicit return value** of that block. This reduces boilerplate and makes code more readable.

However, for early exits or traditional logic flow, the `return` keyword can be used followed by an expression and a semicolon to immediately halt execution and return a value.

```ts
def add(a: any, b: any) -> any
{
    a + b // return value
}

def mul(a: any, b: any) -> any
{
    return a + b; // return statement
}
```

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

---

## Math

### Numeric types

The two most common number types are `i32` and `f32`. The number in the name denotes the size in bits: `i32` is a `32-bit` integer type.

- An integer literal is written as a series of on or more base-10 digits (`0-9`) without leading zeros. The default type is `i32`.

- A floating-point literal is written as a series of two or more base-10 digits (`0-9`) with a point (`.`) somewhere in the middle, indicating the decimal point. The default type is `f32`.

All numeric types allow underscores at any place in the middle. This is useful to write large numbers in a more readable way: `10000` can be written as `100_000`.

```ru
show(1);
show(1.0);
show(100_000);
```

---

## Arithmetic

### Equality and Comparison

Numbers of the same numerical value are considered equal regarding the equality operator `==`.

```ts
show(1 == 1);     // true
show(1.0 == 2.0); // false
```

Besides the equality operator, there are also comparison operators. They determine the relationship between two values.

```ts
show(2 > 1);  // true
show(1 >= 1); // true
show(2 < 1);  // false
show(2 <= 1); // false
```

The universal comparison operator is `<=>`. It compares its operand and returns a value that is either zero (both operands are equal), a positive value (the first operand is bigger), or a negative value (the second operand is bigger). It combines the behavior of all other comparison operators.

```ts
show(1 <=> 1); // 0
show(2 <=> 1); // 1
show(1 <=> 2); // -1
```

---

## Operators

Basic arithmetic operations can be performed with operators. Most operators are *binary* (i.e. two operands), and written in infix notation (i.e. between the operands). Some operators are *unary* (i.e. one operand), and written in prefix notation (i.e. before the operand). The value of the expression is the result of the operation.

```ts
show(1 +  1); // 2        (addition)
show(1 -  1); // 0        (subtraction)
show(2 *  3); // 6        (multiplication)
show(2 ** 4); // 16       (exponentiation)
show(2 / 3);  // 0.666666 (division)
show(3 % 2);  // 1        (modulus)
show(-1);     // -1       (negation)
```

The division `/` operator always returns a `float` value.
An operation between `integer` and `float` operands always returns a float value.
Otherwise, the type is usually the type of the first operand.

### Precedence

In math, there are several rules, like multiplication and division taking precedence over addition and subtraction. Rune operators implement these precedence rules.

A tool to structure operations are parentheses. An operator expression in parentheses always takes precedence over external operators.

```ts
show(4 + 5 * 2);   // 14
show((4 + 5) * 2); // 18
```

---

## Comments

In Rune, comments are used to explain complex logic, provide context for the compiler, or generate documentation for public APIs. They are completely ignored during compilation and have zero impact on the final binary size or performance.

### Single-Line Comments

Single-line comments start with `//`. Everything from the double-slashes to the end of the line is treated as a comment.

```ts
// this is a global configuration value
max_connections = 100; 

x = 5; // you can also place comments at the end of a line
```

### Multi-Line (Block) Comments

Multi-line comments are delimited by `/*` and `*/`. They are ideal for longer explanations or for temporarily disabling large sections of code ("commenting out").

```ts
/*
 * The following algorithm calculates the string length 
 * using SWAR (SIMD Within A Register) techniques 
 * to process 8 bytes at a time for maximum throughput.
 */
def length(s: string) -> u64
{
    // ...
}
```

### Documentation Comments

By convention, Rune uses a specific style of block comments (`/** ... */`) to document public functions and structures. These are typically placed immediately above an `export` declaration to describe the purpose, parameters, and return values.

```ts
/**
 * @brief Safely reads an entire file from a path
 * @param path The absolute or relative path to the file
 * @return The file content as a null-terminated string
 */
export def read_all(path: string) ~> string
{
    // ...
}
```

---

Next: [Control Flow](./Control_Flow)

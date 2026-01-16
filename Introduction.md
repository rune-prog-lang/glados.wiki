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

```ru
show(1 == 1);     // true
show(1.0 == 2.0); // false
```

Besides the equality operator, there are also comparison operators. They determine the relationship between two values.

```ru
show(2 > 1);  // true
show(1 >= 1); // true
show(2 < 1);  // false
show(2 <= 1); // false
```

The universal comparison operator is `<=>`. It compares its operand and returns a value that is either zero (both operands are equal), a positive value (the first operand is bigger), or a negative value (the second operand is bigger). It combines the behavior of all other comparison operators.

```ru
show(1 <=> 1); // 0
show(2 <=> 1); // 1
show(1 <=> 2); // -1
```

---

## Operators

Basic arithmetic operations can be performed with operators. Most operators are *binary* (i.e. two operands), and written in infix notation (i.e. between the operands). Some operators are *unary* (i.e. one operand), and written in prefix notation (i.e. before the operand). The value of the expression is the result of the operation.

```ru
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

```ru
show(4 + 5 * 2);   // 14
show((4 + 5) * 2); // 18
```

---

## Type

The type of a variable is automatically inferred by the compiler. In the above example, it's `string`.
You can also **force** a variable type:

```ru
message1: string = "Hello, Rune!\n";
message2: *char  = "Hello, Rune!\n";
```

### Integer types

| Type | Size | Range | Description |
| :--- | :--- | :--- | :--- |
| `i8` | 1 byte | -128 to 127 | Signed 8-bit integer |
| `i16` | 2 bytes | -32,768 to 32,767 | Signed 16-bit integer |
| `i32` | 4 bytes | -2,147,483,648 to 2,147,483,647 | Signed 32-bit integer (Default) |
| `i64` | 8 bytes | -9.22e18 to 9.22e18 | Signed 64-bit integer |
| `u8` | 1 byte | 0 to 255 | Unsigned 8-bit integer / Byte |
| `u16` | 2 bytes | 0 to 65,535 | Unsigned 16-bit integer |
| `u32` | 4 bytes | 0 to 4,294,967,295 | Unsigned 32-bit integer |
| `u64` | 8 bytes | 0 to 1.84e19 | Unsigned 64-bit integer |

### Floating-Point Types

Rune follows the [IEEE 754 standard](https://en.wikipedia.org/wiki/IEEE_754) for floating-point arithmetic.

| Type | Size | Precision | Description |
| :--- | :--- | :--- | :--- |
| `f32` | 4 bytes | ~7 decimal digits | Single-precision float |
| `f64` | 8 bytes | ~15-17 decimal digits | Double-precision float |

### Logic and Text Types
Text in Rune is handled through single characters and null-terminated strings.

| Type | Size | Description |
| :--- | :--- | :--- |
| `bool` | 1 byte | Logical value: `true` or `false` |
| `char` | 1 byte | Single ASCII/UTF-8 byte character (e.g., `'A'`) |
| `string` | 8 bytes | Pointer to a null-terminated sequence of `char` |

### Memory and Pointer Types
As a mid-level language, Rune provides direct access to memory addresses.

| Type | Size | Description |
| :--- | :--- | :--- |
| `*any` | 8 bytes | Generic untyped pointer (equivalent to `void*` in C) |
| `null` | 0 bytes | Constant representing a zero/empty pointer address |
| `any` | Variable | Special type used in variadic functions or generic contexts |

### Arrays in Rune can be passed as slices or fixed references

| Type | Syntax | Description |
| :--- | :--- | :--- |
| **Array** | `[]any` | A collection of elements of type `any` (e.g., `[]string`) |
| **Variadic** | `...any` | A special type for functions accepting multiple arguments |

---
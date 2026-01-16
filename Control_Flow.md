# Primitive Types

## null (0 byte)

The simplest type is `null`. It has only a single value: `null` and represents the absence of an actual value.

```ts
show(null); // (null)
```

---

## bool (1 byte)

The `bool` type has just two possible values: `true` and `false` which represent the truth values of logic and boolean algebra.

```ts
show(true);  // true
show(false); // false
```

---

## boolean algebra

The following example shows operators for implementing [boolean algebra](https://en.wikipedia.org/wiki/Boolean_algebra) with boolean values:

```ts
a = true;
b = false;

show(a && b); // false (AND)
show(a || b); // true  (OR)
show(!a);     // false (NOT)
show(a != b); // true  (XOR)
show(a == b); // false (EQ)
```

There are different ways to write the boolean algebra operators:
```ts
a = true;
b = false;

show(a and b); // && AND
show(a or b);  // || OR
show(not a);   // !  NOT
```

They always return a `bool` value (`true` or `false`)

---

## Other types

### Integers types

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

### Arrays

| Type | Syntax | Description |
| :--- | :--- | :--- |
| **Array** | `[]any` | A collection of elements of type `any` (e.g., `[]string`) |
| **Variadic** | `...any` | A special type for functions accepting multiple arguments |

---

# Control Flow

Controlling the flow of a program means taking different paths based on conditions. Up until now, every program in this tutorial has been a sequential series of expressions. Now this is going to change.

A conditional clause puts a branch of code behind a gate that only opens `if` + `{` the condition is met.

In the most basic form, it consists of a keyword if followed by an expression serving as the condition. The condition is met when the return value of the expression is truthy. All subsequent expressions are part of the branch until it closes with the token `}`.

```ru
a = 43;
b = 24;

if a + b == 67
{
    show("six seveennn!!!\n");
}
else
{
    show("not fun...\n");
}
```

> [!NOTE]
> You can of course do more complex expressions with boolean algebra

The `else` branch only executes if neither of the previous condition is met. It can always be omitted tough.

---

# Loops

This section introduces the basics of repeated execution of code.

Rune provides three primary ways to repeat execution: `loop` for manual control, `for-in` for collection iteration, and `for-to` for numerical ranges.

## The `loop` statement

The `loop` keyword creates an infinite loop. It is the most low-level looping construct, ideal for event loops, state machines, or scenarios where the exit condition is complex.

```ts
i = 0;

loop
{
    i += 1;
    
    if i > 10
    {
        stop; // exit the loop
    }

    if i % 2 == 0
    {
        next; // skip to the next iteration
    }

    show(i);
}
```

## The `for ... in` loop

The `for-in` loop is a high-level abstraction use to iterate over collections such as **arrays**, **strings** and **pointers**.

```ts
numbers = [10, 20, 30, 40];

for val in numbers
{
    show(val); // show 10 20 30 40
}

str = "Rune";

for c in str 
{
   show(c); // prints 'R', 'u', 'n', 'e'
}
```

---

## The `for ... to` loop

The `for-to` loop is used for numerical ranges. It serves as the idiomatic replacement for the traditional C-Style `while i != n`.

```ts
total = 0;

for i = 1 to 10
{
    total += i;
    ++i;
}
show(total);
```

### Negative ranges

Rune handles descending ranges or negative steps based on the initial and target values:

```ts
for i = 0 to -50
{
    --i;
}
```

---

## Loop Control

Rune use specific keywords to control the flow of execution within any loop:


| Keyword | Description | Equivalent in C/Java |
| :--- | :--- | :--- |
| `stop` | Immediately terminates the loop. | `break` |
| `next` | Skips the rest of the current iteration and starts the next one. | `continue` |

### Nested Loops

`stop` and `next` always refer to the innermost loop in which they are called.

```ts
for i = 1 to 5 {
    loop {
        if check_condition() {
            stop; // Stops the 'loop', stays inside the 'for'
        }
    }
}
```

---

Next: [Functions](./Functions)
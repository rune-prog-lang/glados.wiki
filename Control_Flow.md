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


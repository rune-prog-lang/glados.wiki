# Type Casting

As a mid-level language, Rune balances strict static typing with the flexibility required for systems-level programming. Type casting allows you to explicitly convert a value from one type to another, which is essential when dealing with raw memory, bitwise operations, or mathematical precision.

## The `as` Operator

The `as` keyword is the primary way to perform explicit type conversions. It is used for both primitive conversions (e.g., `i32` to `f32`) and pointer reinterpretations.

```ts
/* primitive conversion */
int = 42;
float = int as f32;

/* pointer reinterpretation */
raw_ptr: *any = allocate(100)?;
byte_ptr = raw_ptr as *u8;
```

---

## Immediate Casting

For literals or concise expressions, Rune supports **Immediate Casting** using the `:` operator. This is particularly useful for ensuring literals are treated `as` a specific width (e.g., `u64` instead of the default `i32`).

```ts
pi = 3.14: f32;     // literal treated as single-precision
large = 100 as u64; // literal treated as unsigned 64-bit
```

---

## The `sizeof` operator

To perform safe casting and memory allocation, you often need to know the size of a type or an expression in bytes. The `sizeof` operator is evaluated at compile-time.

```cpp
size_of_int = sizeof i32;             // returns 4
size_of_ptr = sizeof *any;            // returns 8
size_of_val = sizeof (10: i64 + 5);   // returns 8
```

---

Next: [Pointers & Memory Addresses](./Pointers)
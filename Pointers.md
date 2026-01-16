# Pointers & Memory Addresses

In Rune, pointers are first-class citizens. They provide the "Low-Level" half of the language's power, allowing you to manipulate memory addresses directly. This is vital for building high-performance data structures, interfacing with C, and managing resources without the overhead of a Garbage Collector.

## Reference and Dereference

- **Reference** (`&`): Obtains the memory address of a variable.
- **Dereference** (`*`): Accesses or modifies the value stored at a pointer's address.

```ts
a: i32 = 10;
p: *i32 = &a;  // p now "points" to the address of a

*p = 20;       // the value of 'a' is now 20
new_val = *p;  // read the value back
```

---

## The `*any` Type (8 bytes)

The `*any` type represents a generic **pointer** to an unknown type (equivalent to `void*` in C). Because the compiler doesn't know what `*any` points to, you **cannot** dereference it directly. You must first cast it to a specific type using `as`.

```ts
def process_memory(ptr: *any) -> null
{
    data = ptr as *i32; // cast to a known type
    value = *data;      // now it can be dereferenced
}
```

---

## Pointer Arithmetic (Indexing)

In Rune, pointers and arrays are treated similarly at the memory level. You can use square brackets `[]` on a pointer to perform pointer arithmetic. `ptr[n]` is equivalent to accessing the memory at `ptr + (n * sizeof(Type))`.

```ts
/* allocate memory for 5 integers */
ptr = allocate(5 * sizeof i32)? as *i32;

ptr[0] = 10;
ptr[1] = 20;
ptr[4] = 50;

liberate(ptr);
```

---

## The `null` constant

The `null` primitive represents a pointer that points to address `0`. Always check for `null` when receiving pointers from external functions or memory allocations.

```py
ptr = get_ptr();

if not ptr
{
    error("null pointer!")
}
```

---

Next: [Structs](./Structs)
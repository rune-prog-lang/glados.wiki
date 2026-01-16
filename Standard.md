This section documents the Rune Standard Library (`std`), a collection of high-performance modules designed to provide essential functionality while maintaining the language's mid-level philosophy: zero-cost abstractions with explicit control.
<br>

To build the standard library, follow the [Installation Instructions](./Install)

---

# `std/io` - Input and Output

The `io` module provides unified functions for writing to standard streams and interacting with the file system.

## Standard Output (`show`)

The `show` function is globally overloaded to handle all primitive types. It writes to `stdout`.

```ru
show("The answer is: ");
show(42);
show('\n');
```

Or you can use the variadic reference version to print multiple items at once:

```ru
show("The answer is: ", 42, '\n');
```

### show
This function is overloaded to output various primitive types to the standard output.
```ts
export def show(v: string) -> i32;
export def show(v: i8)     -> i32;
export def show(v: i16)    -> i32;
export def show(v: i32)    -> i32;
export def show(v: i64)    -> i32;
export def show(v: u8)     -> i32;
export def show(v: u16)    -> i32;
export def show(v: u32)    -> i32;
export def show(v: u64)    -> i32;
export def show(v: f32)    -> i32;
export def show(v: f64)    -> i32;
export def show(v: bool)   -> i32;
export def show(v: char)   -> i32;
export def show(v: *any)   -> i32;
```

### show (variadic)

Prints a variable number of arguments of any type to `stdout`.
```ts
export def show(args: ...&any) -> i32;
```

---

## Standard Error (`error`)

Similar to `show` but outputs to `stderr` (File Descriptor 2). It is primarily used for logging failures and diagnostics.

```ru
if not pointer {
    error("Fatal: null pointer encountered\n");
}
```

### error

This function is overloaded to output various primitive types to the standard error stream.

```ts
export def error(v: string) -> null;
export def error(v: i8)     -> null;
export def error(v: i16)    -> null;
export def error(v: i32)    -> null;
export def error(v: i64)    -> null;
export def error(v: u8)     -> null;
export def error(v: u16)    -> null;
export def error(v: u32)    -> null;
export def error(v: u64)    -> null;
export def error(v: f32)    -> null;
export def error(v: f64)    -> null;
export def error(v: bool)   -> null;
export def error(v: char)   -> null;
export def error(v: *any)   -> null;
```

---

## File Operations

Rune provides a safe, fallible API for file system access using system-level file descriptors.

### open_file
Opens a file in read-only mode safely.
```ts
/**
 * @brief opens a file in read-only mode safely
 * @param path the path to the file
 * @return the file descriptor
 */
export def open_file(path: string) ~> i32;
```

### close_file
Closes an open file descriptor.
```ts
/**
 * @brief closes an open file descriptor
 * @param fd the file descriptor to close
 * @return true if successfully closed, false otherwise
 */
export def close_file(fd: i32) -> bool;
```

### get_file_size
Retrieves the total size of a file in bytes.
```ts
/**
 * @brief retrieves the total size of a file in bytes
 * @param fd the file descriptor
 * @return the size of the file in bytes, or -1 on error
 */
export def get_file_size(fd: i32) -> i64;
```

### read_file
Reads the content of an already opened file into a heap-allocated string.
```ts
/**
 * @brief reads the content of an already opened file
 * @param fd the file descriptor
 * @param size the number of bytes to read
 * @return the content as a null-terminated string
 */
export def read_file(fd: i32, size: u64) ~> string;
```

### read_all
Safely reads an entire file from a path in a single operation.
```ts
/**
 * @brief safely reads an entire file from a path
 * @param path the path to the file
 * @return the file content as a null-terminated string
 */
export def read_all(path: string) ~> string;
```

---

# `std/memory` - Memory Management

The `memory` module provides the low-level primitives for heap allocation and manipulation.

### allocate
Allocates a block of memory of the specified size on the heap.
```ts
/**
* @brief allocate memory of given size
* @param size size in bytes
* @return pointer to allocated memory
*/
export def allocate(size: u64) ~> *any;
```

### liberate
Deallocates a block of memory previously allocated on the heap.
```ts
/**
* @brief liberate memory at given pointer
* @param ptr pointer to memory to deallocate
* @return true if freed, false if null
*/
export def liberate(ptr: *any) -> bool;
```

### reallocate
Changes the size of the memory block pointed to by `ptr`.
```ts
/**
* @brief reallocate memory at given pointer to new size
* @param ptr pointer to memory to reallocate
* @param size new size in bytes
* @return pointer to reallocated memory
*/
export def reallocate(ptr: *any, size: u64) ~> *any;
```

### initialize
Sets a block of memory to a specific byte value.
```ts
/**
* @brief initialize memory at given pointer with a value
* @param ptr pointer to memory
* @param size size in bytes
* @param value byte value to set
* @return pointer to initialized memory
*/
export def initialize(ptr: *any, size: u64, value: u8) ~> *any;
```

---

# `std/string` - String Utilities

Optimized utilities for handling null-terminated strings.

### length
Calculates the length of a string using an optimized SWAR algorithm.
```ts
/**
* @brief returns the length of a string
* @param s the string
* @return the length of the string
*/
export def length(s: string) -> u64;
```

### compare
Compares two strings lexicographically.
```ts
/**
* @brief compares two strings
* @param a the first string
* @param b the second string
* @return -1 if a < b, 1 if a > b, 0 if equal
*/
export def compare(a: string, b: string) -> i32;
```

### contains
Checks if a string contains a specific substring.
```ts
/**
 * @brief checks if a string contains a substring
 * @param s the main string
 * @param sub the substring to search for
 * @return true if s contains sub, false otherwise
 */
export def contains(s: string, sub: string) -> bool;
```

---

# `std/assert` - Testing and Diagnostics

The `assert` module provides tools for verifying logic during development.

### assert
Checks a boolean condition and logs the result with a visual indicator.
```ts
/**
* @brief asserts a condition is true, prints message with [✓] or [✗]
* @param condition the boolean to check
* @param message the description of the test
* @return the condition value
*/
export def assert(condition: bool, message: string) -> bool;
```

### assert_eq
Specialized assertion for comparing two strings.
```ts
/**
* @brief asserts that two strings are identical
* @param str1 first string
* @param str2 second string
* @param message the description of the test
* @return true if strings are equal
*/
export def assert_eq(str1: string, str2: string, message: string) -> bool;
```

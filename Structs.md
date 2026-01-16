# Structs and Lifecycle

Structs are the primary mechanism for creating **custom data types** in Rune. They allow you to group related data and define behaviors (**methods**) associated with that data. As a mid-level language, Rune structs provide high-level encapsulation while maintaining a predictable, **C-compatible** memory layout.

## Definition and Fields

A struct is defined with the `struct` keyword. Fields are declared with a name and a type, separated by a colon and terminated by a semicolon `;`.

```crystal
struct Vec2
{
    x: f32;
    y: f32;
}
```

### Direct Instantiation

You can create an instance of a struct using the literal syntax. All fields must be initialized.

```ts
position = Vec2 { x: 10.0, y: 20.0 };
```

---

## methods and `self`

Methods are functions defined inside the body of a struct. To access the data of a specific instance, the first parameter of the method **must** be `self`.

```crystal
struct Player
{
    hp: i32;

    def head(self, amount: i32) -> null
    {
        self.hp += amount;
    }

}
```

---

## Lifecycle: Constructors (new)

In Rune, constructors are typically `static methods` named `new`. They are called directly on the Struct type rather than an instance. Their purpose is to encapsulate the logic required to initialize a new object.

```cpp
struct Vec2
{
    x: f32;
    y: f32;

    /* static constructor */
    def new(x: f32, y: f32) -> Vec2
    {
        Vec2 { x: x, y: y }
    }

}

/* usage */
velocity = Vec2.new(1.0, 5.0);
```

You can overload `new` to provide multiple ways to initialize your structure:

```ts
def new() -> Vec2 { Vec2 { x: 0.0, y: 0.0 } }
```

---

## Lifecycle: Destructors (delete)

Since **Rune 1.0** provides manual memory management without a Garbage Collector, cleaning up resources is crucial. By convention, Rune uses an **instance method** named `delete` to handle deallocation of internal buffers or pointers.

```ts
struct Buffer
{
    data: *any;
    size: u64;

    /* instance destructor */
    def delete(self) -> bool
    {
        if self.data != null
        {
            liberate(self.data); // free the memory heap
        }
        self.data = null;
        true
    }

}

/* usage */
buf = Buffer.new(1024);
// ... do_something() ...
buf.delete(); // explicit cleanup
```

---

Next: [Standard Lib](./Standard)
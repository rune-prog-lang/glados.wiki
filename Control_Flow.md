# Control Flow

## Primitive Types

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
```ru
a = true;
b = false;

show(a and b); // && AND
show(a or b);  // || OR
show(not a);   // !  NOT
```

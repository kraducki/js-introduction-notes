# Java to TS/Playwright Migration Guide

## 1. Variables and Data Types

### Variable Declaration (let vs const)
Modern JS/TS does not use `var` anymore. We have two main ways to declare variables:

| TypeScript | Description |
| :--- | :--- |
| **`const`** `x = 'A';` | **Constant reference**. Default choice for tests (e.g., locators, URLs). You cannot reassign it. |
| **`let`** `x = 'A';` | **Variable**. Use only if the value will change (e.g., a counter in a loop). |

> **Tip:** In TypeScript, you can declare types explicitly (`let age: number = 30;`) or rely on type inference (`let age = 30;`).

### Primitive Types
The type system is simplified compared to Java.
There are exactly **7 primitive data types** in JavaScript. They are immutable and passed by value.

**The "Big Three" (Most common in tests):**
* **`string`**: Text (e.g., `'Hello'`).
* **`boolean`**: Logic (e.g., `true`, `false`).
* **`number`**: Replaces all numeric types (int, double, float, long).
  There is only one number type. All the following formats are valid `number` types:
  ```typescript
  const int = 5;
  const float = 5.0;     // Strictly equal to 5
  const shortFloat = .2; // 0.2
  const scientific = 2e5;// 200,000
  const negative = -0.15;


**The "Empty" Types:**
* **`undefined`**: Variable not initialized.
* **`null`**: Intentional absence of value.

**The "Rare" Types (You will rarely see these in Playwright):**
* **`bigint`**: For integers larger than $2^{53} - 1$.
* **`symbol`**: Unique identifiers (mostly for internal library code).



> **Note:** Everything else (Arrays `[]`, Objects `{}`, Functions) is a **Reference Type (Object)**.


#### Null vs Undefined
This is a key difference from Java (where we only have `null`).

1.  **`undefined`**: Missing value. Variable declared but not initialized (`let x;`). Also, the default return value of `void` functions.
2.  **`null`**: Empty value. Intentional assignment of "nothing" (`let x = null;`).

### Reference Types (Objects)


Complex types are referred to as `object`. 
An object is an entity storing various fields (properties) and functions (methods). Unlike Java, you don't need a Class to create an object; you can use an **Object Literal** `{}`.

```typescript
const person = {
  name: 'Jan',
  age: 30,
  address: {
    city: 'Warsaw',
    country: 'Poland'
  },
  speak() { /* function body */ },
  sleep() { /* function body */ }
};
```

While we commonly distinguish between **Objects** (key-value pairs) and **Arrays**, this is mostly a functional distinction.

> **Key Concept:** Technically, **Arrays are Objects** in JavaScript/TypeScript, not a separate data type.

```typescript
const user = { name: 'Tom' };  // Object
const numbers = [1, 2, 3];     // Array

// Both are strictly objects under the hood:
console.log(typeof user);    // 'object'
console.log(typeof numbers); // 'object' (Not 'array'!)
```

### Type Checking (typeof)
The `typeof` operator allows you to check the type of a variable. It returns the type as a **string**.



```typescript
const count = 5;
const name = 'Alice';

console.log(typeof count);      // 'number'
console.log(typeof name);       // 'string'
console.log(typeof undefined);  // 'undefined'

// ⚠️ Important Edge Case:
console.log(typeof null);       // 'object' (This is a known legacy bug in JS, not a feature)
```


### String Templates (Interpolation)
The equivalent of `String.format()`. We use backticks ( \` ) and `${}`.

```typescript
const id = 123;
const user = 'Admin';

// Java: String msg = "User " + user + " has ID: " + id;
const msg = `User ${user} has ID: ${id}`;
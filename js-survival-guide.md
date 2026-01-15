# Java to TS/Playwright Migration Guide
A concise migration guide for QA Engineers transitioning from Java/Selenium to TypeScript/Playwright.

## 1. Variables and Data Types

### Variable Declaration (let vs const)
Modern JS/TS does not use `var` anymore. We have two main ways to declare variables:

| TypeScript | Description |
| :--- | :--- |
| **`const`** `x = 'A';` | **Constant reference**. Default choice for tests (e.g., locators, URLs). You cannot reassign it. |
| **`let`** `x = 'A';` | **Variable**. Use only if the value will change (e.g., a counter in a loop). |

> **Tip:** In TypeScript, you can declare types explicitly (`let age: number = 30;`) or rely on type inference (`let age = 30;`).

### Declaration vs. Initialization
It is important to distinguish between these two steps, especially regarding the resulting value.

```typescript
let value;      // Declaration (Value is strictly 'undefined' here)
value = 5;      // Initialization
```

### Can I change the type? (JS vs TS)
This is a trap for beginners.

* **In pure JavaScript:** YES. You can assign a number to a variable, and later assign a string to it.
* **In TypeScript:** **NO.** TypeScript creates a safety layer. Once a variable has a type (inferred or explicit), it cannot change (similar to Java).

```typescript
// Pure JavaScript: Allowed
// let x = 10;
// x = 'hello'; // ✅ OK in JS

// TypeScript: Forbidden
let y = 10;     // TS infers type: number
// y = 'hello'; // ❌ Error: Type 'string' is not assignable to type 'number'.
```

### Primitive Types
The type system is simplified compared to Java.
There are exactly **7 primitive data types** in JavaScript. 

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
  ```

**The "Empty" Types:**
* **`undefined`**: Variable not initialized.
* **`null`**: Intentional absence of value.

**The "Rare" Types (You will rarely see these in Playwright):**
* **`bigint`**: For integers larger than $2^{53} - 1$.
* **`symbol`**: Unique identifiers (mostly for internal library code).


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

**Another JavaScript trick:**
Technically, **Arrays are Objects** in JavaScript/TypeScript, not a separate data type:

```typescript
const user = { name: 'Tom' };  // Object
const numbers = [1, 2, 3];     // Array

// Both are strictly objects under the hood:
console.log(typeof user);    // 'object'
console.log(typeof numbers); // 'object' (Not 'array'!)
```

### Mutability
Just like `final` in Java, declaring a variable as `const` prevents **reassignment**, but it does not prevent **mutation** of the object/array itself.

1.  **Primitives (`string`, `number`, etc.):** Completely immutable. You cannot change the value.
2.  **Reference Types (`object`, `array`):**
    * You **cannot** use `=` to assign a completely new object.
    * You **can** modify the contents (properties, array elements).

```typescript
const letters = ['a', 'b', 'c'];

// ❌ ERROR: Reassignment is forbidden
// letters = 5;         // Error: Assignment to constant variable.
// letters = ['x', 'y']; // Error

// ✅ OK: Modifying content is allowed
letters[0] = 'new';     
letters.push('d');

console.log(letters);   // Output: ['new', 'b', 'c', 'd']
```

### Value vs. Reference
Understanding how data is passed is critical for test data management.

1.  **Primitives (Pass by Value):**
    When you assign a primitive to a new variable, a **copy** is created. Changing the new variable does **not** affect the original.

    ```typescript
    let a = 10;
    let b = a;  // Copy value 10 to b
    b = 20;     // Change b

    console.log(a); // 10 (Original remains untouched)
    console.log(b); // 20
    ```
    
2.  **Objects & Arrays (Pass by Reference):**
    When you assign an object to a new variable, you are copying the **reference (address in memory)**, not the object itself. Both variables point to the same "house".

    ```typescript
    const original = { name: 'Alice' };
    const copy = original; // Copy the reference

    copy.name = 'Bob';     // Modify via the "copy"

    console.log(original.name); // 'Bob' (The original is changed too!)
    ```

> **QA Tip:** Beware! Be careful when reusing test data objects across different tests. If one test modifies the object (e.g., adds an ID), subsequent tests using the same object will receive the modified version!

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



### String Concatenation & Templates
Joining strings together (Concatenation) can be done in two ways.

**1. The "Old" Way (Concatenation)**
Using the `+` operator, exactly like in Java.
```typescript
const user = 'Admin';
const msg = 'User ' + user + ' is logged in.'; // Clunky and easy to make mistakes with spaces
```

**2. The "New" Way (Interpolation)** Using backticks ( ` ) and ${}.

This is the equivalent of Java's String.format() but easier. Preferred in Playwright.

```typescript
const id = 123;
const user = 'Admin';

// Java: String msg = "User " + user + " has ID: " + id;
const msg = `User ${user} has ID: ${id}`;
```

### Equality Operators (`==` vs `===`)
In Java, you rely on `==` for primitives and `.equals()` for Objects. In JavaScript/TypeScript, we have two operators for comparison, and the difference is critical.

| Operator | Name | Description | QA Recommendation |
| :--- | :--- | :--- | :--- |
| **`==`** | **Loose Equality** | Performs **Type Coercion**. It attempts to convert values to a common type before comparing. | ❌ **Avoid.** It leads to unpredictable test results. |
| **`===`** | **Strict Equality** | Checks both **Value** AND **Type**. No conversion happens. | ✅ **Always use.** Similar to Java's strong typing mindset. |

**Why is `==` dangerous?**
JavaScript tries to be "helpful" by converting types, which can mask bugs in your tests.

```typescript
const actualValue = '5'; // Value scraped from UI (always string)
const expectedValue = 5; // Value from test data (number)

// ❌ The "Loose" Trap
// JS converts string '5' to number 5 implicitly.
console.log(actualValue == expectedValue);  // true (Test passes, but types are wrong!)

// ✅ The "Strict" Way
// JS checks: is string equal to number? No.
console.log(actualValue === expectedValue); // false (Test fails correctly)
```

## 2. Arrays
Arrays are ordered collections of data, where each element has a unique index. Unlike Java arrays (which have a fixed size), JS/TS arrays are dynamic (like Java's `ArrayList`).

### Declaration
We use square brackets `[]` (Array Literal).

```typescript
const fruits = ['apple', 'cherry', 'pear'];
```

### Mixed Types & Multidimensionality

Arrays can store values of any type simultaneously, including objects and other arrays (multidimensional arrays).
TypeScript

```typescript
// Java would require Object[] for this. 
// TS allows it naturally (though usually we prefer consistent types in tests).
const values = ['apple', 5, { age: 30 }, [1, 2, 3]];
```
### Accessing elements

Just like in Java, indexing starts at **0**.



```typescript
console.log(fruits[0]); // 'apple'
```

### Basic Operations
Common methods used to manipulate arrays.


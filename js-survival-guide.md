# Java to TS/Playwright Migration Guide

## 1. Variables and Data Types

### Variable Declaration (let vs const)
Modern JS/TS does not use `var` anymore. We have two main ways to declare variables:

| Java | TypeScript | Description |
| :--- | :--- | :--- |
| `final String x = "A";` | **`const`** `x = 'A';` | **Constant reference**. Default choice for tests (e.g., locators, URLs). You cannot reassign it. |
| `String x = "A";` | **`let`** `x = 'A';` | **Variable**. Use only if the value will change (e.g., a counter in a loop). |

> **Tip:** In TypeScript, you can declare types explicitly (`let age: number = 30;`) or rely on type inference (`let age = 30;`).

### Primitive Types
The type system is simplified compared to Java.

* **`number`**: Replaces all Java numeric types (`int`, `double`, `float`, `long`).
* **`string`**: Text. You can use `'` (preferred) or `"`.
* **`boolean`**: `true` / `false`.

#### Null vs Undefined
This is a key difference from Java (where we only have `null`).

1.  **`undefined`**: Missing value. Variable declared but not initialized (`let x;`). Also, the default return value of `void` functions.
2.  **`null`**: Empty value. Intentional assignment of "nothing" (`let x = null;`).

> **Debugging:** `typeof undefined` returns `'undefined'`, but `typeof null` returns `'object'` (a historical JS bug).

### String Templates (Interpolation)
The equivalent of `String.format()`. We use backticks ( \` ) and `${}`.

```typescript
const id = 123;
const user = 'Admin';

// Java: String msg = "User " + user + " has ID: " + id;
const msg = `User ${user} has ID: ${id}`;
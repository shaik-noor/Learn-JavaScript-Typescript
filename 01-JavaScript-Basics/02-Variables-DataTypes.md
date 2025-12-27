# 📦 Variables and Data Types

> 💡 **Why This Matters**: Every program works with data. Understanding how to store and manipulate data is the foundation of all programming.

---

## 🎯 Learning Objectives

By the end of this lesson, you will be able to:
- Declare variables using `let`, `const`, and understand why to avoid `var`
- Identify and use all primitive data types
- Understand dynamic typing in JavaScript

---

## ⏱️ Estimated Time: 45 minutes

---

## 🧠 What is a Variable?

Think of a variable as a **labeled box** that holds a value. The label is the variable name, and what's inside is the value.

```
┌─────────────────┐
│    "Alice"      │  ← Value
│   ───────────   │
│     name        │  ← Label (variable name)
└─────────────────┘
```

---

## 📝 Three Ways to Declare Variables

### 1️⃣ `var` (The Old Way) ⚠️

```javascript
var greeting = "Hello";
console.log(greeting); // "Hello"
```

**Why avoid `var`?**
- Function-scoped (not block-scoped) - can lead to bugs
- Can be re-declared - accidents waiting to happen
- Hoisted in confusing ways

> ⚠️ **Rule**: Never use `var` in modern JavaScript. Use `let` or `const` instead.

---

### 2️⃣ `let` (For Changing Values) ✅

Use `let` when the value **will change** later.

```javascript
let score = 0;
console.log(score); // 0

score = 10;         // ✅ Updating is allowed
console.log(score); // 10

// let score = 20;  // ❌ Error! Cannot re-declare in same scope
```

**Real-world examples**:
```javascript
let currentUser = "Alice";
let cartTotal = 0;
let isLoggedIn = false;
let attempts = 0;
```

---

### 3️⃣ `const` (For Fixed Values) ✅

Use `const` when the value **should never change**.

```javascript
const PI = 3.14159;
const COMPANY_NAME = "TechCorp";
const MAX_ATTEMPTS = 3;

// PI = 3.14;  // ❌ Error! Cannot reassign a constant
```

**💡 Pro Tip**: Start with `const`. Only change to `let` if you need to reassign the value. This prevents accidental bugs!

---

## 📊 Data Types

JavaScript has **7 primitive types** and **1 complex type** (objects).

### Primitive Types

| Type | Description | Example |
|------|-------------|---------|
| `string` | Text data | `"Hello"`, `'World'`, `` `Template` `` |
| `number` | Integers and decimals | `42`, `3.14`, `-17` |
| `boolean` | True or false | `true`, `false` |
| `undefined` | Variable declared but not assigned | `let x;` |
| `null` | Intentional "no value" | `let y = null;` |
| `symbol` | Unique identifier | `Symbol('id')` |
| `bigint` | Very large integers | `9007199254740991n` |

---

### 🔤 Strings

Text data wrapped in quotes.

```javascript
// Three ways to create strings
const single = 'Hello';
const double = "World";
const template = `Hello, ${double}!`; // Template literal (best!)

console.log(template); // "Hello, World!"

// String properties and methods
const message = "JavaScript";
console.log(message.length);        // 10
console.log(message.toUpperCase()); // "JAVASCRIPT"
console.log(message[0]);            // "J" (first character)
```

---

### 🔢 Numbers

JavaScript has only one number type for integers AND decimals.

```javascript
const age = 25;           // Integer
const price = 19.99;      // Decimal
const negative = -42;     // Negative
const result = 10 / 3;    // 3.3333...

// Special numbers
console.log(Infinity);     // Infinity
console.log(-Infinity);    // -Infinity
console.log(0 / 0);        // NaN (Not a Number)

// Check if a value is a number
console.log(Number.isNaN(NaN));      // true
console.log(Number.isFinite(100));   // true
```

---

### ✅❌ Booleans

Only two possible values: `true` or `false`.

```javascript
const isActive = true;
const hasPermission = false;
const isAdult = age >= 18;  // true (if age is 25)

// Commonly used in conditions
if (isActive) {
    console.log("User is active");
}
```

---

### ❓ Undefined vs Null

```javascript
// Undefined: "I haven't set a value yet"
let username;
console.log(username);  // undefined

// Null: "I intentionally set this to 'nothing'"
let selectedProduct = null;
console.log(selectedProduct);  // null
```

**Real-world analogy**:
- `undefined` = Empty parking spot (no car assigned)
- `null` = Reserved parking spot (intentionally empty)

---

## 🔄 Dynamic Typing

JavaScript figures out the type automatically - you don't need to declare it!

```javascript
let data = 42;              // data is a number
console.log(typeof data);   // "number"

data = "Now I'm text";      // data is now a string
console.log(typeof data);   // "string"

data = true;                // data is now a boolean
console.log(typeof data);   // "boolean"
```

> 💡 **Note**: This flexibility is powerful but can cause bugs. TypeScript (which you'll learn later!) adds type safety.

---

## 🔍 The `typeof` Operator

Check the type of any value:

```javascript
console.log(typeof "Hello");     // "string"
console.log(typeof 42);          // "number"
console.log(typeof true);        // "boolean"
console.log(typeof undefined);   // "undefined"
console.log(typeof null);        // "object" ⚠️ (JavaScript bug!)
console.log(typeof {});          // "object"
console.log(typeof []);          // "object" (arrays are objects)
```

---

## 💡 Pro Tips

1. **Use `const` by default**, switch to `let` only when needed
2. **Use meaningful names**: `userAge` not `x` or `a`
3. **Use camelCase**: `firstName`, `isLoggedIn`, `totalPrice`
4. **UPPERCASE for true constants**: `const MAX_SIZE = 100`

---

## ⚠️ Common Mistakes to Avoid

### ❌ Mistake 1: Using `var`
```javascript
// Bad
var name = "John";

// Good
const name = "John";
```

### ❌ Mistake 2: Forgetting `const`/`let`
```javascript
// Bad (creates global variable!)
username = "Alice";

// Good
const username = "Alice";
```

### ❌ Mistake 3: Using reserved words
```javascript
// Bad - these are reserved!
// let class = "Math";
// let function = "test";

// Good
let className = "Math";
let functionName = "test";
```

---

## ✅ Try It Yourself

### Exercise 1: Personal Info
Create variables for your personal information:

```javascript
// Your code here:
const firstName = _____;
const lastName = _____;
let age = _____;
const isStudent = _____;

// Then print them:
console.log(`${firstName} ${lastName}, Age: ${age}, Student: ${isStudent}`);
```

### Exercise 2: Type Detective
What will `typeof` return for each? Guess first, then check!

```javascript
console.log(typeof "123");      // ???
console.log(typeof 123);        // ???
console.log(typeof true);       // ???
console.log(typeof undefined);  // ???
console.log(typeof null);       // ???
```

### Exercise 3: Temperature Converter
Create variables for a temperature converter:

```javascript
const celsiusTemp = 25;
const fahrenheitTemp = _____; // Calculate: (celsius * 9/5) + 32

console.log(`${celsiusTemp}°C = ${fahrenheitTemp}°F`);
// Should output: "25°C = 77°F"
```

---

## 🎯 Challenge: User Profile

Create a complete user profile using variables:

```javascript
// Create these variables:
// - fullName (string)
// - age (number)
// - email (string)
// - isVerified (boolean)
// - accountBalance (number)
// - lastLogin (null - user hasn't logged in yet)

// Then create a profile message using template literals:
// "Welcome back, [name]! Balance: $[balance]. Verified: [yes/no]"
```

---

## 📚 Quick Reference

```javascript
// Variable Declaration
const fixedValue = "I never change";
let changingValue = "I can be updated";

// Data Types
"string"        // Text
42              // Number
true / false    // Boolean
undefined       // Not assigned
null            // Intentionally empty

// Type Checking
typeof value    // Returns type as string
```

---

## 🏆 Checkpoint

Before moving on, make sure you can:
- [ ] Explain the difference between `let` and `const`
- [ ] List all 7 primitive data types
- [ ] Use `typeof` to check a variable's type
- [ ] Create strings using template literals
- [ ] Understand why `var` should be avoided

---

## 📚 What's Next?

Now that you can store data, let's learn how to **manipulate** it!

**Next up**: [Operators](./03-Operators.md) - Arithmetic, comparison, and logical operations

You're doing great! Keep going! 💪

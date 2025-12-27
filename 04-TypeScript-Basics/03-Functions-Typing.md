# 🔧 Typing Functions

> 💡 **Why This Matters**: Functions are where most bugs hide. Typing your functions means TypeScript can catch incorrect arguments, missing returns, and mishandled edge cases before runtime!

---

## 🎯 Learning Objectives

By the end of this lesson, you will be able to:
- Type function parameters and return values
- Work with optional and default parameters
- Use rest parameters
- Create function type aliases
- Understand function overloads
- Type callback functions

---

## ⏱️ Estimated Time: 35 minutes

---

## 📝 Basic Function Typing

### Function Declarations

```typescript
// Parameter types and return type
function add(a: number, b: number): number {
    return a + b;
}

console.log(add(5, 3));    // ✓ 8
// console.log(add("5", 3)); // ❌ Error: string is not assignable to number

// Return type is inferred, but explicit is often better
function greet(name: string): string {
    return `Hello, ${name}!`;
}
```

### Arrow Functions

```typescript
// Full syntax
const multiply = (a: number, b: number): number => {
    return a * b;
};

// Short syntax for single expressions
const divide = (a: number, b: number): number => a / b;

// Type annotation separately
const subtract: (a: number, b: number) => number = (a, b) => a - b;
```

### Function Expressions

```typescript
const square = function(n: number): number {
    return n * n;
};
```

---

## ❓ Optional Parameters

Mark parameters as optional with `?`:

```typescript
function greet(name: string, greeting?: string): string {
    // greeting is string | undefined
    return `${greeting || "Hello"}, ${name}!`;
}

console.log(greet("Alice"));           // "Hello, Alice!"
console.log(greet("Bob", "Welcome"));  // "Welcome, Bob!"
```

> ⚠️ **Rule**: Optional parameters must come AFTER required parameters!

```typescript
// ❌ Error! Optional before required
// function wrong(name?: string, age: number) { }

// ✓ Correct
function right(age: number, name?: string) { }
```

---

## 🎛️ Default Parameters

Provide default values (makes parameter optional automatically):

```typescript
function createUser(
    name: string,
    age: number = 18,
    role: string = "user"
): object {
    return { name, age, role };
}

console.log(createUser("Alice"));           // { name: "Alice", age: 18, role: "user" }
console.log(createUser("Bob", 25));         // { name: "Bob", age: 25, role: "user" }
console.log(createUser("Charlie", 30, "admin"));  // { name: "Charlie", age: 30, role: "admin" }
```

---

## 📦 Rest Parameters

Collect multiple arguments into an array:

```typescript
function sum(...numbers: number[]): number {
    return numbers.reduce((total, n) => total + n, 0);
}

console.log(sum(1, 2, 3));          // 6
console.log(sum(10, 20, 30, 40));   // 100

// Mix with regular parameters
function logWithPrefix(prefix: string, ...messages: string[]): void {
    messages.forEach(msg => console.log(`${prefix}: ${msg}`));
}

logWithPrefix("INFO", "Starting app", "Loading config", "Ready");
```

---

## 🔄 Function Types

Describe the shape of a function:

```typescript
// Function type alias
type MathOperation = (a: number, b: number) => number;

// Use the type
const add: MathOperation = (a, b) => a + b;
const subtract: MathOperation = (a, b) => a - b;
const multiply: MathOperation = (a, b) => a * b;

// Function type inline
let compare: (a: number, b: number) => boolean;
compare = (x, y) => x > y;

// Function as parameter
function calculate(a: number, b: number, operation: MathOperation): number {
    return operation(a, b);
}

console.log(calculate(10, 5, add));       // 15
console.log(calculate(10, 5, subtract));  // 5
console.log(calculate(10, 5, multiply));  // 50
```

---

## 📞 Callback Functions

Type functions passed as arguments:

```typescript
// Simple callback
function fetchData(callback: (data: string) => void): void {
    setTimeout(() => {
        callback("Data loaded!");
    }, 1000);
}

fetchData((data) => {
    console.log(data);  // "Data loaded!"
});

// Callback with error handling
type Callback<T> = (error: Error | null, result?: T) => void;

function loadUser(id: number, callback: Callback<{ name: string }>): void {
    setTimeout(() => {
        if (id <= 0) {
            callback(new Error("Invalid ID"));
        } else {
            callback(null, { name: "Alice" });
        }
    }, 100);
}

loadUser(1, (error, user) => {
    if (error) {
        console.error(error.message);
    } else {
        console.log(user?.name);
    }
});
```

---

## 🎭 Function Overloads

Define multiple signatures for a function:

```typescript
// Overload signatures (no body)
function format(value: string): string;
function format(value: number): string;
function format(value: Date): string;

// Implementation signature (with body)
function format(value: string | number | Date): string {
    if (typeof value === "string") {
        return value.toUpperCase();
    } else if (typeof value === "number") {
        return value.toFixed(2);
    } else {
        return value.toISOString();
    }
}

console.log(format("hello"));     // "HELLO"
console.log(format(3.14159));     // "3.14"
console.log(format(new Date())); // "2024-01-01T00:00:00.000Z"

// More complex overload
function createElement(tag: "a"): HTMLAnchorElement;
function createElement(tag: "div"): HTMLDivElement;
function createElement(tag: "span"): HTMLSpanElement;
function createElement(tag: string): HTMLElement;
function createElement(tag: string): HTMLElement {
    return document.createElement(tag);
}

const anchor = createElement("a");    // Type: HTMLAnchorElement
const div = createElement("div");     // Type: HTMLDivElement
const span = createElement("span");   // Type: HTMLSpanElement
const other = createElement("p");     // Type: HTMLElement
```

---

## 🏗️ Object Parameter Pattern

Use object parameters for functions with many options:

```typescript
// ❌ Too many parameters - easy to mix up order
function createUserBad(
    name: string,
    age: number,
    email: string,
    isAdmin: boolean,
    department: string
) { }

// ✓ Object parameter - clear and flexible
type CreateUserOptions = {
    name: string;
    age: number;
    email: string;
    isAdmin?: boolean;
    department?: string;
};

function createUser(options: CreateUserOptions) {
    const { name, age, email, isAdmin = false, department = "general" } = options;
    return { name, age, email, isAdmin, department };
}

// Clear at call site - order doesn't matter
createUser({
    email: "alice@mail.com",
    name: "Alice",
    age: 25
});

// With destructuring directly in parameters
function createUser2({ 
    name, 
    age, 
    email, 
    isAdmin = false, 
    department = "general" 
}: CreateUserOptions) {
    return { name, age, email, isAdmin, department };
}
```

---

## 🔀 Generic Functions (Preview)

Functions that work with any type:

```typescript
// Basic generic function
function identity<T>(value: T): T {
    return value;
}

const num = identity(42);        // Type: number
const str = identity("hello");   // Type: string

// Generic with array
function firstElement<T>(arr: T[]): T | undefined {
    return arr[0];
}

const first = firstElement([1, 2, 3]);      // Type: number | undefined
const firstStr = firstElement(["a", "b"]);  // Type: string | undefined

// Multiple type parameters
function pair<T, U>(first: T, second: U): [T, U] {
    return [first, second];
}

const p = pair("hello", 42);  // Type: [string, number]
```

> 📚 We'll cover generics in depth in the TypeScript Intermediate module!

---

## 🧭 The `this` Parameter

Explicitly type `this` in callbacks:

```typescript
interface User {
    name: string;
    greet(this: User): void;
}

const user: User = {
    name: "Alice",
    greet() {
        console.log(`Hello, I'm ${this.name}`);
    }
};

user.greet();  // ✓ Works

// const greetFn = user.greet;
// greetFn();  // ❌ Error: this is not User
```

---

## 💡 Pro Tips

1. **Always type parameters** - Return types can often be inferred
2. **Use object parameters** for 3+ arguments
3. **Prefer type aliases** for complex function types
4. **Use overloads** when return type depends on input
5. **Type your callbacks** - Helps catch bugs in event handlers

---

## ⚠️ Common Mistakes

### ❌ Forgetting to type callback parameters
```typescript
// Bad - 'e' has implicit any
button.addEventListener('click', (e) => {
    console.log(e.target);
});

// Good
button.addEventListener('click', (e: MouseEvent) => {
    console.log(e.target);
});
```

### ❌ Wrong void return
```typescript
// Bad - arrow function with implicit return
const fn: () => void = () => "hello";  // Returns string, typed as void!

// This works but is misleading - be careful
```

### ❌ Mixing optional and default
```typescript
// Redundant - default already makes it optional
function greet(name: string, greeting?: string = "Hello") { }

// Just use default
function greet(name: string, greeting: string = "Hello") { }
```

---

## ✅ Try It Yourself

### Exercise 1: Type These Functions

```typescript
// Add types to these functions

// 1. Calculate average of numbers
function average(numbers) {
    return numbers.reduce((sum, n) => sum + n, 0) / numbers.length;
}

// 2. Filter by property  
function filterByProp(arr, prop, value) {
    return arr.filter(item => item[prop] === value);
}

// 3. Format price
function formatPrice(amount, currency, showSymbol) {
    const symbols = { USD: "$", EUR: "€", GBP: "£" };
    const symbol = showSymbol ? symbols[currency] : "";
    return `${symbol}${amount.toFixed(2)}`;
}
```

### Exercise 2: Create Function Types

```typescript
// Create type aliases for these function signatures:

// 1. A validator that takes a string and returns boolean
type Validator = _____

// 2. An event handler that takes Event and returns void
type EventHandler = _____

// 3. A transformer that takes T and returns T
type Transformer<T> = _____
```

### Exercise 3: Implement with Overloads

```typescript
// Create a 'parse' function that:
// - Returns number when given string of digits
// - Returns boolean when given "true" or "false"
// - Returns array when given comma-separated values

// Overloads:
function parse(input: string, type: "number"): number;
function parse(input: string, type: "boolean"): boolean;
function parse(input: string, type: "array"): string[];

// Implementation:
function parse(input: string, type: string): _____ {
    // Your code here
}
```

---

## 🏆 Checkpoint

Before moving on, make sure you can:
- [ ] Type function parameters and return values
- [ ] Use optional and default parameters
- [ ] Type rest parameters
- [ ] Create function type aliases
- [ ] Write basic function overloads
- [ ] Type callback functions

---

## 🎉 Module Complete!

Congratulations! You've completed TypeScript Basics! 🎊

You now understand:
- ✅ TypeScript setup and configuration
- ✅ Basic static types
- ✅ Function typing

---

## 📚 What's Next?

Ready for more powerful TypeScript features!

**Next up**: [Interfaces vs Types](../05-TypeScript-Intermediate/01-Interfaces-vs-Types.md)

You're making excellent progress! 🚀

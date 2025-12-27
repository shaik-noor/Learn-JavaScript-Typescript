# 📊 Basic Static Types

> 💡 **Why Types?** Types help you catch bugs before your code runs. Instead of discovering errors in production, TypeScript shows them in your editor as you type!

---

## 🎯 Learning Objectives

By the end of this lesson, you will be able to:
- Use primitive types (string, number, boolean, etc.)
- Work with arrays and tuples
- Understand `any`, `unknown`, `void`, and `never`
- Create type aliases
- Use union and literal types
- Apply type assertions

---

## ⏱️ Estimated Time: 40 minutes

---

## 🔤 Primitive Types

The basic building blocks, same as JavaScript but now with types!

```typescript
// String
let username: string = "Alice";
let greeting: string = `Hello, ${username}!`;

// Number (integers and decimals)
let age: number = 25;
let price: number = 19.99;
let hex: number = 0xff;

// Boolean
let isActive: boolean = true;
let hasPermission: boolean = false;

// Null and Undefined
let nothing: null = null;
let notDefined: undefined = undefined;

// Symbol
let id: symbol = Symbol("id");

// BigInt
let hugeNumber: bigint = 9007199254740991n;
```

---

## 🔮 Type Inference

TypeScript is smart - it often figures out types automatically!

```typescript
// Explicit typing
let name: string = "Bob";

// Type inference (TypeScript infers string)
let name2 = "Bob";  // Hover in VS Code - it knows it's a string!

// When to be explicit:
// 1. When declaring without initialization
let score: number;
score = 100;

// 2. When the type isn't obvious
let data: (string | number)[] = [];

// 3. For function parameters and returns
function greet(name: string): string {
    return `Hello, ${name}`;
}
```

> 💡 **Pro Tip**: Let TypeScript infer when it can, be explicit when needed.

---

## 📦 Arrays

Two syntaxes for array types:

```typescript
// Syntax 1: type[]
let numbers: number[] = [1, 2, 3, 4, 5];
let names: string[] = ["Alice", "Bob"];

// Syntax 2: Array<type>
let scores: Array<number> = [100, 95, 87];
let items: Array<string> = ["apple", "banana"];

// Mixed arrays with union types
let mixed: (string | number)[] = [1, "two", 3, "four"];

// Array of objects
let users: { name: string; age: number }[] = [
    { name: "Alice", age: 25 },
    { name: "Bob", age: 30 }
];
```

---

## 📍 Tuples

Fixed-length arrays with known types at each position.

```typescript
// Basic tuple
let person: [string, number] = ["Alice", 25];
console.log(person[0]);  // "Alice" (string)
console.log(person[1]);  // 25 (number)

// Named tuples (TypeScript 4.0+)
let user: [name: string, age: number, active: boolean] = ["Bob", 30, true];

// Destructuring tuples
const [name, age] = person;
console.log(name);  // "Alice"

// Common use: Function that returns multiple values
function getCoordinates(): [number, number] {
    return [10, 20];
}

const [x, y] = getCoordinates();

// Optional elements
let partial: [string, number?] = ["Alice"];  // Second element optional
```

---

## ❓ Special Types

### `any` - The Escape Hatch ⚠️

Turns off type checking. **Avoid when possible!**

```typescript
let anything: any = "hello";
anything = 42;          // ✓ No error
anything = true;        // ✓ No error
anything.foo.bar.baz;   // ✓ No error (but will crash at runtime!)

// When you might use any:
// - Migrating from JavaScript
// - Working with dynamic data you can't type
// - Third-party libraries without types
```

### `unknown` - Safe Any

Like `any`, but requires type checking before use.

```typescript
let data: unknown = "hello";

// Can't use directly - ❌
// console.log(data.toUpperCase());

// Must narrow the type first ✓
if (typeof data === "string") {
    console.log(data.toUpperCase());  // TypeScript knows it's a string here
}

// Or use type assertion (if you're sure)
console.log((data as string).toUpperCase());
```

> 💡 **Rule**: Use `unknown` instead of `any` when you don't know the type.

### `void` - No Return Value

For functions that don't return anything.

```typescript
function logMessage(msg: string): void {
    console.log(msg);
    // No return statement
}

// Variable with void (uncommon)
let noValue: void = undefined;
```

### `never` - Never Returns

For functions that never complete normally.

```typescript
// Throws an error
function throwError(message: string): never {
    throw new Error(message);
}

// Infinite loop
function infiniteLoop(): never {
    while (true) {
        // Forever...
    }
}

// Used in exhaustive checks
type Status = "active" | "inactive";

function handleStatus(status: Status): string {
    switch (status) {
        case "active":
            return "User is active";
        case "inactive":
            return "User is inactive";
        default:
            // If we add a new status, TypeScript will error here
            const exhaustive: never = status;
            return exhaustive;
    }
}
```

---

## 🔀 Union Types

A value can be one of several types.

```typescript
// String OR number
let id: string | number;
id = "abc123";  // ✓
id = 123;       // ✓
// id = true;   // ❌ Error!

// With arrays
let mixedArray: (string | number)[] = [1, "two", 3];

// Function parameter
function formatId(id: string | number): string {
    // Type narrowing - check the type
    if (typeof id === "string") {
        return id.toUpperCase();
    }
    return id.toString();
}

// Nullable value
let username: string | null = null;
username = "Alice";
```

---

## 📝 Literal Types

Exact values as types!

```typescript
// String literals
let direction: "north" | "south" | "east" | "west";
direction = "north";  // ✓
// direction = "up";  // ❌ Error!

// Number literals
let dice: 1 | 2 | 3 | 4 | 5 | 6;
dice = 4;   // ✓
// dice = 7; // ❌ Error!

// Boolean literal (rarely used directly)
let alwaysTrue: true = true;

// Combined with other types
let response: "success" | "error" | null = null;
response = "success";
```

---

## 🏷️ Type Aliases

Give types a name for reusability.

```typescript
// Simple alias
type ID = string | number;

let userId: ID = "user_123";
let productId: ID = 456;

// Object type alias
type User = {
    name: string;
    age: number;
    email?: string;  // Optional property
};

const user: User = {
    name: "Alice",
    age: 25
};

// Complex unions
type Status = "pending" | "approved" | "rejected";
type ApiResponse = {
    status: Status;
    data: unknown;
    timestamp: number;
};

// Type alias with generics (preview!)
type Container<T> = {
    value: T;
};

const numberContainer: Container<number> = { value: 42 };
const stringContainer: Container<string> = { value: "hello" };
```

---

## 🎯 Type Assertions

Tell TypeScript "trust me, I know the type."

```typescript
// as syntax (preferred)
let value: unknown = "hello";
let length: number = (value as string).length;

// Angle bracket syntax (not in JSX)
let length2: number = (<string>value).length;

// DOM elements (common use case)
const input = document.getElementById("myInput") as HTMLInputElement;
input.value = "Hello!";

// With fetch
interface User {
    name: string;
    age: number;
}

async function getUser(): Promise<User> {
    const response = await fetch('/api/user');
    const data = await response.json() as User;
    return data;
}

// Force assertion (be careful!)
let x: unknown = "hello";
// let num: number = x as number;  // ❌ Error! Can't assert string to number
let num: number = x as unknown as number;  // Works, but dangerous!
```

> ⚠️ **Warning**: Type assertions bypass type checking. Use them carefully!

---

## 🔒 Non-null Assertion

Tell TypeScript a value is definitely not null/undefined.

```typescript
function getUser(): { name: string } | null {
    return { name: "Alice" };
}

const user = getUser();

// Without assertion - error
// console.log(user.name);  // ❌ Object is possibly 'null'

// With optional chaining (safe)
console.log(user?.name);  // ✓ "Alice" or undefined

// With non-null assertion (when you're sure)
console.log(user!.name);  // ✓ "Alice"
```

---

## 💡 Pro Tips

1. **Avoid `any`** - Use `unknown` and narrow the type
2. **Let TypeScript infer** - Don't over-annotate
3. **Use type aliases** - For complex or reusable types
4. **Use literal types** - For constrained values
5. **Be careful with assertions** - They bypass type checking

---

## ⚠️ Common Mistakes

### ❌ Using `any` everywhere
```typescript
// Bad
let data: any = getApiResponse();

// Good
let data: unknown = getApiResponse();
if (isUser(data)) {
    console.log(data.name);
}
```

### ❌ Wrong array syntax
```typescript
// This is a tuple, not an array of numbers OR strings!
let wrong: [number | string] = [1];  // Tuple with 1 element

// This is an array of numbers OR strings
let right: (number | string)[] = [1, "two", 3];
```

### ❌ Forgetting optional properties
```typescript
type User = {
    name: string;
    email?: string;  // Optional
};

const user: User = { name: "Alice" };  // ✓ email is optional

// Accessing optional - might be undefined!
console.log(user.email?.toUpperCase());  // Use optional chaining
```

---

## ✅ Try It Yourself

### Exercise 1: Type the Variables

```typescript
// Add types to these variables
let title = "TypeScript Course";
let students = 150;
let isPublished = true;
let tags = ["typescript", "javascript", "programming"];
let rating = null;

// Your solution:
let title: _____ = "TypeScript Course";
// ... etc
```

### Exercise 2: Create Type Aliases

```typescript
// Create types for:
// 1. A Product with name (string), price (number), inStock (boolean)
// 2. A status that can be "pending", "shipped", or "delivered"
// 3. An OrderItem with product (Product), quantity (number)

type Product = _____
type OrderStatus = _____
type OrderItem = _____
```

### Exercise 3: Fix the Errors

```typescript
// Fix the type errors in this code
function processValue(value: unknown) {
    // We want to return value.toUpperCase() if it's a string
    // Or value * 2 if it's a number
    // Otherwise return null
}
```

---

## 🏆 Checkpoint

Before moving on, make sure you can:
- [ ] Use all primitive types
- [ ] Create typed arrays and tuples
- [ ] Explain the difference between `any` and `unknown`
- [ ] Use union types and literal types
- [ ] Create type aliases
- [ ] Apply type assertions safely

---

## 📚 What's Next?

Now let's learn how to type functions properly!

**Next up**: [Function Typing](./03-Functions-Typing.md)

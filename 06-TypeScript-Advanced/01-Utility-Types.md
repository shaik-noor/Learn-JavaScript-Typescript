# 🧰 Utility Types

> 💡 **Why Utility Types?** TypeScript provides built-in type utilities that help transform and manipulate types. They're like functions for types - and they'll save you tons of repetitive type definitions!

---

## 🎯 Learning Objectives

By the end of this lesson, you will be able to:
- Use common utility types: Partial, Required, Readonly, Pick, Omit
- Apply Record, Exclude, Extract
- Work with ReturnType, Parameters, and InstanceType
- Combine utility types for complex transformations

---

## ⏱️ Estimated Time: 40 minutes

---

## 📦 Working with Object Properties

### `Partial<T>` - All Properties Optional

Makes all properties of `T` optional.

```typescript
interface User {
    id: number;
    name: string;
    email: string;
    age: number;
}

// All properties become optional
type PartialUser = Partial<User>;
// Equivalent to:
// { id?: number; name?: string; email?: string; age?: number; }

// Great for update functions!
function updateUser(id: number, updates: Partial<User>): User {
    const user = getUserById(id);
    return { ...user, ...updates };
}

updateUser(1, { name: "Alice" });  // ✓ Only updating name
updateUser(1, { age: 26, email: "new@mail.com" });  // ✓ Multiple fields
```

### `Required<T>` - All Properties Required

Makes all properties of `T` required (opposite of Partial).

```typescript
interface Config {
    apiUrl?: string;
    timeout?: number;
    retries?: number;
}

// All properties now required
type RequiredConfig = Required<Config>;
// Equivalent to:
// { apiUrl: string; timeout: number; retries: number; }

function initApp(config: RequiredConfig): void {
    console.log(`API: ${config.apiUrl}`);
    console.log(`Timeout: ${config.timeout}`);
}

// Must provide all properties!
initApp({
    apiUrl: "https://api.example.com",
    timeout: 5000,
    retries: 3
});
```

### `Readonly<T>` - All Properties Readonly

Makes all properties of `T` readonly (immutable).

```typescript
interface State {
    count: number;
    user: string | null;
}

const initialState: Readonly<State> = {
    count: 0,
    user: null
};

// initialState.count = 5;  // ❌ Error: Cannot assign to 'count'

// Common pattern: Redux-like state
type AppState = Readonly<{
    users: User[];
    loading: boolean;
    error: string | null;
}>;
```

### `Pick<T, K>` - Select Specific Properties

Creates a type with only the specified properties.

```typescript
interface User {
    id: number;
    name: string;
    email: string;
    password: string;
    createdAt: Date;
}

// Only pick specific properties
type UserPreview = Pick<User, "id" | "name">;
// Equivalent to: { id: number; name: string; }

type PublicUser = Pick<User, "id" | "name" | "email">;
// Equivalent to: { id: number; name: string; email: string; }

// Useful for API responses that hide sensitive data
function getPublicUser(user: User): PublicUser {
    return {
        id: user.id,
        name: user.name,
        email: user.email
    };
}
```

### `Omit<T, K>` - Exclude Specific Properties

Creates a type without the specified properties (opposite of Pick).

```typescript
interface User {
    id: number;
    name: string;
    email: string;
    password: string;
}

// Omit sensitive fields
type SafeUser = Omit<User, "password">;
// Equivalent to: { id: number; name: string; email: string; }

// Omit multiple fields
type UserInput = Omit<User, "id" | "createdAt">;
// For creating a new user, you don't need id yet

// Great for form inputs!
interface Article {
    id: number;
    title: string;
    content: string;
    authorId: number;
    createdAt: Date;
    updatedAt: Date;
}

type ArticleInput = Omit<Article, "id" | "createdAt" | "updatedAt">;
// What you need to create an article
```

---

## 🗺️ Creating Object Types

### `Record<K, T>` - Build Object Types

Creates an object type with keys K and values T.

```typescript
// String keys, string values
type Dictionary = Record<string, string>;

const translations: Dictionary = {
    hello: "hola",
    goodbye: "adiós"
};

// Specific string literal keys
type Status = "pending" | "approved" | "rejected";
type StatusMessages = Record<Status, string>;

const messages: StatusMessages = {
    pending: "Your request is pending",
    approved: "Congratulations! You're approved",
    rejected: "Sorry, your request was rejected"
};

// Object with known keys and typed values
type UserRoles = Record<"admin" | "user" | "guest", string[]>;

const permissions: UserRoles = {
    admin: ["read", "write", "delete"],
    user: ["read", "write"],
    guest: ["read"]
};
```

---

## 🎯 Working with Union Types

### `Exclude<T, U>` - Remove Types from Union

Removes types from T that are assignable to U.

```typescript
type AllTypes = string | number | boolean | null | undefined;

// Remove null and undefined
type NonNullable = Exclude<AllTypes, null | undefined>;
// Result: string | number | boolean

// Remove strings
type NoStrings = Exclude<AllTypes, string>;
// Result: number | boolean | null | undefined

// Practical example
type Status = "active" | "inactive" | "pending" | "deleted";
type VisibleStatus = Exclude<Status, "deleted">;
// Result: "active" | "inactive" | "pending"
```

### `Extract<T, U>` - Keep Only Matching Types

Keeps only types from T that are assignable to U (opposite of Exclude).

```typescript
type AllTypes = string | number | boolean | (() => void);

// Extract only functions
type Functions = Extract<AllTypes, Function>;
// Result: () => void

// Extract primitives
type Primitives = Extract<AllTypes, string | number | boolean>;
// Result: string | number | boolean

// Practical example
type EventName = "click" | "focus" | "blur" | "keydown" | "keyup";
type KeyboardEvents = Extract<EventName, "keydown" | "keyup">;
// Result: "keydown" | "keyup"
```

### `NonNullable<T>` - Remove null and undefined

```typescript
type MaybeString = string | null | undefined;

type DefinitelyString = NonNullable<MaybeString>;
// Result: string

// Practical example
function getValue(): string | null {
    return Math.random() > 0.5 ? "value" : null;
}

function processValue(value: NonNullable<ReturnType<typeof getValue>>) {
    console.log(value.toUpperCase());  // ✓ No null check needed
}
```

---

## 🔧 Function Type Utilities

### `ReturnType<T>` - Get Function Return Type

```typescript
function createUser(name: string, age: number) {
    return {
        id: Math.random(),
        name,
        age,
        createdAt: new Date()
    };
}

// Extract the return type
type User = ReturnType<typeof createUser>;
// Result: { id: number; name: string; age: number; createdAt: Date }

// With arrow functions
const fetchData = async () => {
    const response = await fetch('/api/data');
    return response.json();
};

type FetchResult = ReturnType<typeof fetchData>;
// Result: Promise<any>
```

### `Parameters<T>` - Get Function Parameters

```typescript
function greet(name: string, age: number, greeting?: string) {
    return `${greeting || "Hello"}, ${name}! You are ${age}.`;
}

type GreetParams = Parameters<typeof greet>;
// Result: [name: string, age: number, greeting?: string]

// Use individual parameters
type FirstParam = Parameters<typeof greet>[0];  // string
type SecondParam = Parameters<typeof greet>[1]; // number

// Useful for wrapper functions
function logAndCall<T extends (...args: any[]) => any>(
    fn: T,
    ...args: Parameters<T>
): ReturnType<T> {
    console.log("Calling with:", args);
    return fn(...args);
}

logAndCall(greet, "Alice", 25);  // ✓ Type-safe!
```

### `ConstructorParameters<T>` - Get Constructor Parameters

```typescript
class User {
    constructor(
        public name: string,
        public age: number,
        public email: string
    ) {}
}

type UserParams = ConstructorParameters<typeof User>;
// Result: [name: string, age: number, email: string]

// Useful for factory functions
function createInstance<T extends new (...args: any[]) => any>(
    Constructor: T,
    ...args: ConstructorParameters<T>
): InstanceType<T> {
    return new Constructor(...args);
}

const user = createInstance(User, "Alice", 25, "alice@mail.com");
```

### `InstanceType<T>` - Get Instance Type

```typescript
class Database {
    connect() { }
    query(sql: string) { }
}

type DbInstance = InstanceType<typeof Database>;
// Result: Database

// With abstract classes
abstract class BaseService {
    abstract process(): void;
}

// InstanceType gets the instance type, not the class itself
type ServiceInstance = InstanceType<typeof BaseService>;
```

---

## 🔗 Combining Utility Types

Real power comes from combining them:

```typescript
interface User {
    id: number;
    name: string;
    email: string;
    password: string;
    createdAt: Date;
    updatedAt: Date;
}

// Read-only public user data
type SafeUser = Readonly<Omit<User, "password">>;

// Update input - partial, no id or dates
type UserUpdate = Partial<Omit<User, "id" | "createdAt" | "updatedAt">>;

// Create input - required fields, no id or dates
type UserCreate = Required<Pick<User, "name" | "email" | "password">>;

// API response transformations
interface ApiUser {
    id: number;
    attributes: {
        name: string;
        email: string;
    };
    meta: {
        createdAt: string;
        updatedAt: string;
    };
}

// Pick specific fields and make readonly
type UserCard = Readonly<Pick<User, "id" | "name">>;
```

---

## 📋 Quick Reference

| Utility | Description |
|---------|-------------|
| `Partial<T>` | All properties optional |
| `Required<T>` | All properties required |
| `Readonly<T>` | All properties readonly |
| `Pick<T, K>` | Keep only specified keys |
| `Omit<T, K>` | Remove specified keys |
| `Record<K, T>` | Object with keys K, values T |
| `Exclude<T, U>` | Remove types from union |
| `Extract<T, U>` | Keep matching types |
| `NonNullable<T>` | Remove null/undefined |
| `ReturnType<T>` | Function return type |
| `Parameters<T>` | Function parameter types |
| `InstanceType<T>` | Class instance type |

---

## 💡 Pro Tips

1. **Chain utility types** for complex transformations
2. **Use `Partial` for update operations** where any field can change
3. **Use `Pick`/`Omit` for API boundaries** - hide internal fields
4. **Use `Readonly` for immutable state** like Redux
5. **Use `Record` for dictionaries** and lookup objects

---

## ✅ Try It Yourself

### Exercise 1: API Types

```typescript
interface Product {
    id: string;
    name: string;
    price: number;
    description: string;
    category: string;
    stock: number;
    createdAt: Date;
    updatedAt: Date;
}

// Create types for:
// 1. ProductPreview - just id, name, price (for list views)
// 2. ProductUpdate - partial, without id and dates
// 3. ProductCreate - required name, price, category; optional description
// 4. ReadonlyProduct - immutable product
```

### Exercise 2: Function Utilities

```typescript
function processOrder(
    orderId: string,
    items: string[],
    total: number,
    options?: { express: boolean }
) {
    return { success: true, orderId, processedAt: new Date() };
}

// Extract:
// 1. The return type of processOrder
// 2. The parameter types as a tuple
// 3. Just the type of the third parameter (total)
```

---

## 🏆 Checkpoint

Before moving on, make sure you can:
- [ ] Use Partial, Required, and Readonly
- [ ] Use Pick and Omit to select properties
- [ ] Create object types with Record
- [ ] Filter unions with Exclude and Extract
- [ ] Extract function and constructor types
- [ ] Combine multiple utility types

---

## 📚 What's Next?

Now let's learn to create our own utility types!

**Next up**: [Advanced Types](./02-Advanced-Types.md)

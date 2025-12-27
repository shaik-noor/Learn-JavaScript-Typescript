# 🔀 Interfaces vs Type Aliases

> 💡 **Why This Matters**: Understanding when to use interfaces vs type aliases is essential for writing maintainable TypeScript. Both can define object shapes, but they have different strengths!

---

## 🎯 Learning Objectives

By the end of this lesson, you will be able to:
- Create interfaces for object shapes
- Use type aliases effectively
- Know when to use interfaces vs types
- Extend and merge interfaces
- Create intersection types
- Use index signatures

---

## ⏱️ Estimated Time: 40 minutes

---

## 📋 Interfaces

Interfaces define the **shape** of objects - what properties and methods they must have.

### Basic Interface

```typescript
interface User {
    id: number;
    name: string;
    email: string;
}

const user: User = {
    id: 1,
    name: "Alice",
    email: "alice@mail.com"
};

// ❌ Error: missing required property
// const badUser: User = { id: 1, name: "Bob" };

// ❌ Error: extra property (with strict object literals)
// const extraUser: User = { id: 1, name: "Bob", email: "...", extra: true };
```

### Optional Properties

```typescript
interface Product {
    id: number;
    name: string;
    price: number;
    description?: string;  // Optional
    discount?: number;     // Optional
}

const product: Product = {
    id: 1,
    name: "Widget",
    price: 29.99
    // description and discount are optional
};
```

### Readonly Properties

```typescript
interface Config {
    readonly apiKey: string;
    readonly baseUrl: string;
    timeout: number;
}

const config: Config = {
    apiKey: "secret123",
    baseUrl: "https://api.example.com",
    timeout: 5000
};

config.timeout = 10000;  // ✓ OK
// config.apiKey = "new";  // ❌ Error: cannot assign to readonly
```

### Methods in Interfaces

```typescript
interface Calculator {
    value: number;
    add(n: number): number;
    subtract(n: number): number;
    reset(): void;
}

const calc: Calculator = {
    value: 0,
    add(n) {
        this.value += n;
        return this.value;
    },
    subtract(n) {
        this.value -= n;
        return this.value;
    },
    reset() {
        this.value = 0;
    }
};
```

---

## 🏷️ Type Aliases

Type aliases create a name for any type, including primitives, unions, and more.

### Basic Type Alias

```typescript
// Simple alias
type ID = string | number;

// Object type
type User = {
    id: ID;
    name: string;
    email: string;
};

// Union type
type Status = "pending" | "approved" | "rejected";

// Tuple type
type Coordinates = [number, number];

// Function type
type Formatter = (input: string) => string;
```

### Type Alias vs Interface for Objects

```typescript
// Interface way
interface UserInterface {
    name: string;
    age: number;
}

// Type alias way
type UserType = {
    name: string;
    age: number;
};

// Both work the same for objects!
const user1: UserInterface = { name: "Alice", age: 25 };
const user2: UserType = { name: "Bob", age: 30 };
```

---

## 🔄 Key Differences

### 1. Extending / Combining

**Interfaces use `extends`:**
```typescript
interface Animal {
    name: string;
}

interface Dog extends Animal {
    breed: string;
    bark(): void;
}

// Multiple inheritance
interface Pet extends Animal {
    owner: string;
}

interface ServiceDog extends Dog, Pet {
    role: string;
}
```

**Types use intersections (`&`):**
```typescript
type Animal = {
    name: string;
};

type Dog = Animal & {
    breed: string;
    bark(): void;
};

// Combining multiple types
type Pet = Animal & {
    owner: string;
};

type ServiceDog = Dog & Pet & {
    role: string;
};
```

### 2. Declaration Merging (Interfaces Only!)

Interfaces with the same name merge automatically:

```typescript
interface User {
    name: string;
}

interface User {
    age: number;
}

// Result: User has both name AND age
const user: User = {
    name: "Alice",
    age: 25
};
```

Types cannot merge:
```typescript
type User = { name: string; };
// type User = { age: number; };  // ❌ Error: Duplicate identifier
```

### 3. What Types Can Do (That Interfaces Can't)

```typescript
// Union types
type StringOrNumber = string | number;  // ✓

// Mapped types
type Readonly<T> = { readonly [K in keyof T]: T[K] };  // ✓

// Conditional types
type IsString<T> = T extends string ? true : false;  // ✓

// Tuple types
type Point = [number, number];  // ✓

// Primitive aliases
type ID = string;  // ✓
```

---

## 📊 When to Use Which?

| Use Interface When... | Use Type When... |
|----------------------|------------------|
| Defining object shapes | Defining union types |
| Using polymorphism/OOP | Creating complex types |
| Need declaration merging | Using mapped/conditional types |
| Public API (libraries) | Need tuple types |
| Class implementation | Primitive aliases |

### Simple Rule of Thumb

> 💡 **Default to `interface` for objects, use `type` for everything else**

```typescript
// ✓ Interface for objects
interface User {
    name: string;
    age: number;
}

// ✓ Type for unions, tuples, aliases
type Status = "active" | "inactive";
type ID = string | number;
type Point = [number, number];
type Formatter = (s: string) => string;
```

---

## 📑 Index Signatures

Allow dynamic property names:

```typescript
// String index
interface Dictionary {
    [key: string]: string;
}

const translations: Dictionary = {
    hello: "hola",
    goodbye: "adiós",
    thanks: "gracias"
};

// Number index (for array-like objects)
interface NumberList {
    [index: number]: string;
}

const list: NumberList = ["a", "b", "c"];

// Mixed: specific + dynamic properties
interface Config {
    name: string;                    // Required
    version: number;                 // Required
    [key: string]: string | number;  // Allow any other string/number
}

const config: Config = {
    name: "MyApp",
    version: 1,
    author: "Alice",
    maxRetries: 3
};
```

---

## 🔧 Utility: Extending Built-in Types

```typescript
// Extend the built-in Error
interface CustomError extends Error {
    code: string;
    timestamp: Date;
}

// Extend the Window object
interface Window {
    myCustomProperty: string;
}

window.myCustomProperty = "Hello!";  // ✓ No error now
```

---

## 🎯 Real-World Examples

### API Response Types

```typescript
interface ApiResponse<T> {
    data: T;
    status: number;
    message: string;
    timestamp: Date;
}

interface User {
    id: number;
    name: string;
    email: string;
}

interface Post {
    id: number;
    title: string;
    content: string;
    authorId: number;
}

// Usage
type UserResponse = ApiResponse<User>;
type PostListResponse = ApiResponse<Post[]>;

async function getUser(id: number): Promise<UserResponse> {
    const response = await fetch(`/api/users/${id}`);
    return response.json();
}
```

### React Component Props

```typescript
interface ButtonProps {
    children: React.ReactNode;
    variant?: "primary" | "secondary" | "danger";
    size?: "sm" | "md" | "lg";
    disabled?: boolean;
    onClick?: () => void;
}

// Extend HTML button props
interface ButtonPropsExtended extends 
    React.ButtonHTMLAttributes<HTMLButtonElement> {
    variant?: "primary" | "secondary";
    isLoading?: boolean;
}
```

### Database Models

```typescript
interface BaseModel {
    id: number;
    createdAt: Date;
    updatedAt: Date;
}

interface User extends BaseModel {
    email: string;
    username: string;
    passwordHash: string;
}

interface Post extends BaseModel {
    title: string;
    content: string;
    authorId: number;
    published: boolean;
}

interface Comment extends BaseModel {
    content: string;
    postId: number;
    userId: number;
}
```

---

## 💡 Pro Tips

1. **Prefer interfaces for public APIs** - They have better error messages
2. **Use types for computed types** - When you need unions or mapped types
3. **Don't mix unnecessarily** - Pick one style per codebase if possible
4. **Use intersection for mixins** - `type Combined = A & B`
5. **Leverage declaration merging** - For extending third-party types

---

## ⚠️ Common Mistakes

### ❌ Extending types with `extends`
```typescript
type Animal = { name: string };
// interface Dog extends Animal { }  // ❌ Can't extend type with interface

// ✓ Use intersection
type Dog = Animal & { breed: string };

// ✓ Or interface extending type (this works!)
interface Dog extends Animal {
    breed: string;
}
```

### ❌ Using `implements` with union types
```typescript
type Shape = Circle | Square;
// class MyShape implements Shape { }  // ❌ Can't implement union

// ✓ Use interface instead
interface IShape {
    getArea(): number;
}
class MyShape implements IShape {
    getArea() { return 0; }
}
```

---

## ✅ Try It Yourself

### Exercise 1: Create Interfaces

```typescript
// Create interfaces for a blog system:
// 1. Author (id, name, bio?, avatarUrl?)
// 2. Category (id, name, slug)
// 3. Post (id, title, content, author, categories[], publishedAt?)

interface Author {
    // Your code
}

interface Category {
    // Your code
}

interface Post {
    // Your code
}
```

### Exercise 2: Extend Interfaces

```typescript
// Create a base interface and extend it:
// 1. BaseEntity (id, createdAt, updatedAt)
// 2. User extends BaseEntity (email, name)
// 3. Admin extends User (permissions[])
```

### Exercise 3: Index Signature

```typescript
// Create a type for a form data object:
// - Can have any string properties
// - Values can be string, number, or boolean
// - Must have a 'formName' string property

interface FormData {
    // Your code
}
```

---

## 🏆 Checkpoint

Before moving on, make sure you can:
- [ ] Create interfaces with required and optional properties
- [ ] Create type aliases for various types
- [ ] Explain when to use interface vs type
- [ ] Extend interfaces
- [ ] Use intersection types
- [ ] Create index signatures

---

## 📚 What's Next?

Now let's learn about TypeScript classes and access modifiers!

**Next up**: [Classes & Access Modifiers](./02-Classes.md)

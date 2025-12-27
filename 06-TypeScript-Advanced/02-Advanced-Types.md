# 🔮 Advanced Types

> 💡 **Why Advanced Types?** These patterns let you build powerful, flexible type systems. You'll use them to create reusable utilities, enforce complex constraints, and write truly type-safe code!

---

## 🎯 Learning Objectives

By the end of this lesson, you will be able to:
- Create mapped types
- Build conditional types
- Use template literal types
- Apply the `infer` keyword
- Create discriminated unions
- Build recursive types

---

## ⏱️ Estimated Time: 50 minutes

---

## 🗺️ Mapped Types

Transform one type into another by iterating over its properties.

### Basic Mapped Type

```typescript
// The classic Readonly implementation
type MyReadonly<T> = {
    readonly [K in keyof T]: T[K];
};

interface User {
    name: string;
    age: number;
}

type ReadonlyUser = MyReadonly<User>;
// Result: { readonly name: string; readonly age: number; }

// Make all properties optional
type MyPartial<T> = {
    [K in keyof T]?: T[K];
};

// Make all properties required
type MyRequired<T> = {
    [K in keyof T]-?: T[K];  // -? removes optional
};
```

### Modifying Property Types

```typescript
// Make all properties nullable
type Nullable<T> = {
    [K in keyof T]: T[K] | null;
};

// Make all properties Promise
type Async<T> = {
    [K in keyof T]: Promise<T[K]>;
};

interface User {
    name: string;
    age: number;
}

type AsyncUser = Async<User>;
// Result: { name: Promise<string>; age: Promise<number>; }

// Wrap values in getter functions
type Getters<T> = {
    [K in keyof T as `get${Capitalize<string & K>}`]: () => T[K];
};

type UserGetters = Getters<User>;
// Result: { getName: () => string; getAge: () => number; }
```

### Key Remapping (TypeScript 4.1+)

```typescript
// Rename keys
type Prefixed<T, P extends string> = {
    [K in keyof T as `${P}${Capitalize<string & K>}`]: T[K];
};

interface User {
    name: string;
    age: number;
}

type PrefixedUser = Prefixed<User, "user">;
// Result: { userName: string; userAge: number; }

// Filter out certain properties
type RemoveNeverProperties<T> = {
    [K in keyof T as T[K] extends never ? never : K]: T[K];
};

// Get only method-like properties
type MethodsOnly<T> = {
    [K in keyof T as T[K] extends Function ? K : never]: T[K];
};

interface Example {
    id: number;
    name: string;
    greet(): void;
    process(data: string): string;
}

type ExampleMethods = MethodsOnly<Example>;
// Result: { greet: () => void; process: (data: string) => string; }
```

---

## ❓ Conditional Types

Types that depend on conditions - like `if` for types!

### Basic Conditional

```typescript
// Syntax: T extends U ? X : Y
type IsString<T> = T extends string ? true : false;

type A = IsString<"hello">;  // true
type B = IsString<42>;       // false

// Check if array
type IsArray<T> = T extends any[] ? true : false;

type C = IsArray<number[]>;  // true
type D = IsArray<string>;    // false
```

### Practical Conditionals

```typescript
// Unwrap array type
type UnwrapArray<T> = T extends (infer U)[] ? U : T;

type E = UnwrapArray<string[]>;  // string
type F = UnwrapArray<number>;    // number

// Unwrap promise
type UnwrapPromise<T> = T extends Promise<infer U> ? U : T;

type G = UnwrapPromise<Promise<string>>;  // string
type H = UnwrapPromise<number>;           // number

// Get value type or never
type StringOrNever<T> = T extends string ? T : never;

type I = StringOrNever<"hello">;  // "hello"
type J = StringOrNever<42>;       // never
```

### Distributive Conditional Types

When T is a union, conditional types distribute over each member!

```typescript
type ToArray<T> = T extends any ? T[] : never;

type K = ToArray<string | number>;
// Result: string[] | number[] (NOT (string | number)[])

// Non-distributive version (wrap in tuple)
type ToArrayNonDist<T> = [T] extends [any] ? T[] : never;

type L = ToArrayNonDist<string | number>;
// Result: (string | number)[]
```

---

## 🔍 The `infer` Keyword

Extract types from complex type structures.

```typescript
// Extract return type (like ReturnType utility)
type MyReturnType<T> = T extends (...args: any[]) => infer R ? R : never;

function greet(name: string): string {
    return `Hello, ${name}!`;
}

type GreetReturn = MyReturnType<typeof greet>;  // string

// Extract first parameter type
type FirstParam<T> = T extends (first: infer F, ...rest: any[]) => any ? F : never;

type GP = FirstParam<(name: string, age: number) => void>;  // string

// Extract array element type
type ArrayElement<T> = T extends (infer E)[] ? E : never;

type AE = ArrayElement<string[]>;  // string

// Extract Promise value
type Awaited<T> = T extends Promise<infer U> 
    ? U extends Promise<any> 
        ? Awaited<U>  // Recursively unwrap nested promises
        : U 
    : T;

type AW = Awaited<Promise<Promise<string>>>;  // string
```

---

## 🔤 Template Literal Types

String manipulation at the type level!

```typescript
// Basic template
type Greeting = `Hello, ${string}!`;

const g1: Greeting = "Hello, World!";  // ✓
const g2: Greeting = "Hello, Alice!";  // ✓
// const g3: Greeting = "Hi, World!";  // ❌ Error

// With unions - creates all combinations!
type Color = "red" | "green" | "blue";
type Size = "small" | "large";

type ColoredSize = `${Color}-${Size}`;
// "red-small" | "red-large" | "green-small" | "green-large" | "blue-small" | "blue-large"

// Event names
type EventType = "click" | "focus" | "blur";
type EventHandler = `on${Capitalize<EventType>}`;
// "onClick" | "onFocus" | "onBlur"
```

### String Manipulation Types

```typescript
// Built-in string utilities
type Upper = Uppercase<"hello">;      // "HELLO"
type Lower = Lowercase<"HELLO">;      // "hello"
type Cap = Capitalize<"hello">;       // "Hello"
type Uncap = Uncapitalize<"Hello">;   // "hello"

// Create getter names
type PropToGetter<T extends string> = `get${Capitalize<T>}`;

type NameGetter = PropToGetter<"name">;  // "getName"
type AgeGetter = PropToGetter<"age">;    // "getAge"

// Parse string patterns
type ExtractRouteParams<T extends string> = 
    T extends `${string}/:${infer Param}/${infer Rest}` 
        ? Param | ExtractRouteParams<`/${Rest}`>
        : T extends `${string}/:${infer Param}` 
            ? Param 
            : never;

type Params = ExtractRouteParams<"/users/:userId/posts/:postId">;
// Result: "userId" | "postId"
```

---

## 🏷️ Discriminated Unions

Unions with a common "tag" property for type narrowing.

```typescript
// The discriminant property
interface Circle {
    kind: "circle";
    radius: number;
}

interface Rectangle {
    kind: "rectangle";
    width: number;
    height: number;
}

interface Triangle {
    kind: "triangle";
    base: number;
    height: number;
}

type Shape = Circle | Rectangle | Triangle;

// Type narrowing through discriminant
function getArea(shape: Shape): number {
    switch (shape.kind) {
        case "circle":
            // TypeScript knows shape is Circle here
            return Math.PI * shape.radius ** 2;
        case "rectangle":
            // TypeScript knows shape is Rectangle here
            return shape.width * shape.height;
        case "triangle":
            // TypeScript knows shape is Triangle here
            return (shape.base * shape.height) / 2;
        default:
            // Exhaustive check
            const _exhaustive: never = shape;
            return _exhaustive;
    }
}

// API Response pattern
type ApiResponse<T> = 
    | { status: "success"; data: T }
    | { status: "error"; error: string }
    | { status: "loading" };

function handleResponse<T>(response: ApiResponse<T>): void {
    switch (response.status) {
        case "success":
            console.log("Data:", response.data);
            break;
        case "error":
            console.error("Error:", response.error);
            break;
        case "loading":
            console.log("Loading...");
            break;
    }
}
```

---

## 🔄 Recursive Types

Types that reference themselves.

```typescript
// JSON value type
type JsonValue = 
    | string 
    | number 
    | boolean 
    | null 
    | JsonValue[] 
    | { [key: string]: JsonValue };

const json: JsonValue = {
    name: "Alice",
    age: 25,
    tags: ["developer", "designer"],
    address: {
        city: "NYC",
        zip: 10001
    }
};

// Deeply nested readonly
type DeepReadonly<T> = T extends object
    ? { readonly [K in keyof T]: DeepReadonly<T[K]> }
    : T;

interface User {
    name: string;
    address: {
        city: string;
        zip: number;
    };
}

type DeepReadonlyUser = DeepReadonly<User>;
// All properties at all levels are readonly

// Deeply partial
type DeepPartial<T> = T extends object
    ? { [K in keyof T]?: DeepPartial<T[K]> }
    : T;

// Flatten nested arrays
type Flatten<T> = T extends (infer U)[]
    ? Flatten<U>
    : T;

type Nested = number[][][][];
type Flat = Flatten<Nested>;  // number
```

---

## 🛠️ Real-World Examples

### Form Validation Types

```typescript
type ValidationRule<T> = {
    [K in keyof T]?: ((value: T[K]) => string | null)[];
};

interface LoginForm {
    email: string;
    password: string;
    rememberMe: boolean;
}

const rules: ValidationRule<LoginForm> = {
    email: [
        (v) => !v ? "Email required" : null,
        (v) => !v.includes("@") ? "Invalid email" : null
    ],
    password: [
        (v) => !v ? "Password required" : null,
        (v) => v.length < 8 ? "Too short" : null
    ]
};
```

### API Client Types

```typescript
type ApiEndpoints = {
    "/users": { GET: User[]; POST: User };
    "/users/:id": { GET: User; PUT: User; DELETE: void };
    "/posts": { GET: Post[]; POST: Post };
};

type HttpMethod = "GET" | "POST" | "PUT" | "DELETE";

type ApiClient = {
    [Path in keyof ApiEndpoints]: {
        [Method in keyof ApiEndpoints[Path]]: () => Promise<ApiEndpoints[Path][Method]>;
    };
};
```

### Event Emitter Types

```typescript
type EventMap = {
    login: { userId: number; timestamp: Date };
    logout: { userId: number };
    message: { from: string; text: string };
};

type TypedEventEmitter<Events> = {
    on<K extends keyof Events>(
        event: K,
        handler: (data: Events[K]) => void
    ): void;
    emit<K extends keyof Events>(event: K, data: Events[K]): void;
};
```

---

## 💡 Pro Tips

1. **Start simple** - Build complex types from simpler parts
2. **Use `infer`** to extract types from structures
3. **Add exhaustive checks** in discriminated union switches
4. **Test your types** - Create test variables to verify
5. **Document complex types** - Future you will thank you

---

## ✅ Try It Yourself

### Exercise 1: Create a DeepMutable Type

```typescript
// Opposite of DeepReadonly - make all nested properties mutable
type DeepMutable<T> = {
    // Your code here
};
```

### Exercise 2: Create a Path Type

```typescript
// Extract all possible paths from a nested object
type Paths<T> = // Your code here

interface User {
    name: string;
    address: {
        city: string;
        country: string;
    };
}

type UserPaths = Paths<User>;
// Should be: "name" | "address" | "address.city" | "address.country"
```

---

## 🏆 Checkpoint

Before moving on, make sure you can:
- [ ] Create mapped types with key remapping
- [ ] Write conditional types
- [ ] Use `infer` to extract types
- [ ] Work with template literal types
- [ ] Build discriminated unions
- [ ] Create recursive types

---

## 📚 What's Next?

Time for the final topic - Decorators!

**Next up**: [Decorators](./03-Decorators.md)

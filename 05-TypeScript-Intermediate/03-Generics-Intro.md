# 🎯 Generics

> 💡 **Why Generics?** Generics let you write flexible, reusable code that works with any type while maintaining type safety. Think of them as "variables for types"!

---

## 🎯 Learning Objectives

By the end of this lesson, you will be able to:
- Create generic functions
- Use generic interfaces and type aliases
- Build generic classes
- Apply constraints to generics
- Work with multiple type parameters
- Use default generic types

---

## ⏱️ Estimated Time: 45 minutes

---

## 🤔 The Problem: Why Generics?

Without generics, you'd need separate functions for each type:

```typescript
// ❌ Repetitive and hard to maintain
function getFirstNumber(arr: number[]): number | undefined {
    return arr[0];
}

function getFirstString(arr: string[]): string | undefined {
    return arr[0];
}

function getFirstBoolean(arr: boolean[]): boolean | undefined {
    return arr[0];
}

// Or use 'any' and lose type safety
function getFirst(arr: any[]): any {
    return arr[0];  // Type is 'any' - not helpful!
}
```

With generics:

```typescript
// ✅ One function, any type, full type safety!
function getFirst<T>(arr: T[]): T | undefined {
    return arr[0];
}

const firstNum = getFirst([1, 2, 3]);     // Type: number | undefined
const firstStr = getFirst(["a", "b"]);    // Type: string | undefined
const firstBool = getFirst([true, false]); // Type: boolean | undefined
```

---

## 📝 Generic Function Syntax

The `<T>` is a **type parameter** - like a variable that holds a type.

```typescript
// Basic syntax
function identity<T>(value: T): T {
    return value;
}

// TypeScript infers T from the argument
const num = identity(42);        // T is number
const str = identity("hello");   // T is string

// Or specify explicitly
const explicit = identity<number>(42);

// With arrow functions
const identity2 = <T>(value: T): T => value;
```

### Multiple Type Parameters

```typescript
// Two type parameters
function pair<T, U>(first: T, second: U): [T, U] {
    return [first, second];
}

const p1 = pair("hello", 42);   // [string, number]
const p2 = pair(true, [1, 2]);  // [boolean, number[]]

// Map-like function
function mapPair<T, U>(pair: [T, T], fn: (item: T) => U): [U, U] {
    return [fn(pair[0]), fn(pair[1])];
}

const doubled = mapPair([5, 10], n => n * 2);  // [10, 20]
```

---

## 📋 Generic Interfaces

```typescript
// Generic interface for a container
interface Box<T> {
    value: T;
    getValue(): T;
}

const numberBox: Box<number> = {
    value: 42,
    getValue() {
        return this.value;
    }
};

const stringBox: Box<string> = {
    value: "hello",
    getValue() {
        return this.value;
    }
};

// Generic interface for API responses
interface ApiResponse<T> {
    data: T;
    status: number;
    message: string;
}

interface User {
    id: number;
    name: string;
}

interface Post {
    id: number;
    title: string;
}

const userResponse: ApiResponse<User> = {
    data: { id: 1, name: "Alice" },
    status: 200,
    message: "Success"
};

const postsResponse: ApiResponse<Post[]> = {
    data: [
        { id: 1, title: "First Post" },
        { id: 2, title: "Second Post" }
    ],
    status: 200,
    message: "Success"
};
```

---

## 🏷️ Generic Type Aliases

```typescript
// Simple generic type
type Nullable<T> = T | null;

let maybeNumber: Nullable<number> = 42;
maybeNumber = null;

// Generic for dictionary/map
type Dict<T> = {
    [key: string]: T;
};

const scores: Dict<number> = {
    alice: 95,
    bob: 87,
    charlie: 92
};

const settings: Dict<boolean> = {
    darkMode: true,
    notifications: false
};

// Generic for async results
type Result<T, E = Error> = 
    | { success: true; data: T }
    | { success: false; error: E };

function processResult<T>(result: Result<T>): void {
    if (result.success) {
        console.log("Data:", result.data);
    } else {
        console.log("Error:", result.error.message);
    }
}
```

---

## 🏗️ Generic Classes

```typescript
class Stack<T> {
    private items: T[] = [];
    
    push(item: T): void {
        this.items.push(item);
    }
    
    pop(): T | undefined {
        return this.items.pop();
    }
    
    peek(): T | undefined {
        return this.items[this.items.length - 1];
    }
    
    isEmpty(): boolean {
        return this.items.length === 0;
    }
    
    size(): number {
        return this.items.length;
    }
}

// Stack of numbers
const numberStack = new Stack<number>();
numberStack.push(1);
numberStack.push(2);
numberStack.push(3);
console.log(numberStack.pop());  // 3

// Stack of strings
const stringStack = new Stack<string>();
stringStack.push("hello");
stringStack.push("world");
console.log(stringStack.peek());  // "world"
```

---

## 🔒 Generic Constraints

Limit what types can be used with your generic:

### Using `extends`

```typescript
// T must have a 'length' property
function getLength<T extends { length: number }>(item: T): number {
    return item.length;
}

getLength("hello");      // ✓ 5 (strings have length)
getLength([1, 2, 3]);    // ✓ 3 (arrays have length)
getLength({ length: 10 }); // ✓ 10 (object with length)
// getLength(42);         // ❌ Error: number doesn't have length

// Constraint with interface
interface HasId {
    id: number;
}

function getById<T extends HasId>(items: T[], id: number): T | undefined {
    return items.find(item => item.id === id);
}

const users = [
    { id: 1, name: "Alice" },
    { id: 2, name: "Bob" }
];

const user = getById(users, 1);  // { id: 1, name: "Alice" }
```

### Using `keyof`

```typescript
// K must be a key of T
function getProperty<T, K extends keyof T>(obj: T, key: K): T[K] {
    return obj[key];
}

const person = { name: "Alice", age: 25, email: "alice@mail.com" };

const name = getProperty(person, "name");   // Type: string
const age = getProperty(person, "age");     // Type: number
// getProperty(person, "invalid");          // ❌ Error: not a valid key

// Pick specific properties
function pick<T, K extends keyof T>(obj: T, keys: K[]): Pick<T, K> {
    const result = {} as Pick<T, K>;
    keys.forEach(key => {
        result[key] = obj[key];
    });
    return result;
}

const partial = pick(person, ["name", "email"]);
// Type: { name: string; email: string }
```

---

## 🎯 Default Type Parameters

```typescript
// Default to string if no type provided
interface Container<T = string> {
    value: T;
}

const strContainer: Container = { value: "hello" };  // T = string
const numContainer: Container<number> = { value: 42 };

// Multiple parameters with defaults
type ApiResult<T = unknown, E = Error> = {
    data?: T;
    error?: E;
};

const result1: ApiResult = { data: "hello" };           // T = unknown, E = Error
const result2: ApiResult<number> = { data: 42 };         // T = number, E = Error
const result3: ApiResult<string, string> = { error: "Oops" };  // Custom error type
```

---

## 🛠️ Practical Generic Utilities

### Generic Fetch Wrapper

```typescript
async function fetchJson<T>(url: string): Promise<T> {
    const response = await fetch(url);
    if (!response.ok) {
        throw new Error(`HTTP error! Status: ${response.status}`);
    }
    return response.json() as Promise<T>;
}

interface User {
    id: number;
    name: string;
    email: string;
}

interface Post {
    id: number;
    title: string;
    body: string;
}

// Full type safety!
const user = await fetchJson<User>('/api/users/1');
console.log(user.name);  // TypeScript knows this is string

const posts = await fetchJson<Post[]>('/api/posts');
console.log(posts[0].title);  // TypeScript knows this is string
```

### Generic Event Emitter

```typescript
class EventEmitter<Events extends Record<string, any>> {
    private listeners: {
        [K in keyof Events]?: ((data: Events[K]) => void)[];
    } = {};
    
    on<K extends keyof Events>(event: K, callback: (data: Events[K]) => void): void {
        if (!this.listeners[event]) {
            this.listeners[event] = [];
        }
        this.listeners[event]!.push(callback);
    }
    
    emit<K extends keyof Events>(event: K, data: Events[K]): void {
        this.listeners[event]?.forEach(callback => callback(data));
    }
}

// Define events and their data types
interface AppEvents {
    login: { userId: number; timestamp: Date };
    logout: { userId: number };
    error: { message: string; code: number };
}

const emitter = new EventEmitter<AppEvents>();

emitter.on('login', (data) => {
    console.log(`User ${data.userId} logged in`);  // TypeScript knows the shape
});

emitter.emit('login', { userId: 1, timestamp: new Date() });  // ✓ Type-checked!
// emitter.emit('login', { userId: "1" });  // ❌ Error: userId must be number
```

### Generic State Manager

```typescript
class Store<State> {
    private state: State;
    private subscribers: ((state: State) => void)[] = [];
    
    constructor(initialState: State) {
        this.state = initialState;
    }
    
    getState(): State {
        return this.state;
    }
    
    setState(update: Partial<State>): void {
        this.state = { ...this.state, ...update };
        this.notify();
    }
    
    subscribe(callback: (state: State) => void): () => void {
        this.subscribers.push(callback);
        return () => {
            this.subscribers = this.subscribers.filter(cb => cb !== callback);
        };
    }
    
    private notify(): void {
        this.subscribers.forEach(cb => cb(this.state));
    }
}

// Usage
interface AppState {
    user: string | null;
    theme: 'light' | 'dark';
    count: number;
}

const store = new Store<AppState>({
    user: null,
    theme: 'light',
    count: 0
});

store.subscribe(state => {
    console.log('State changed:', state);
});

store.setState({ user: 'Alice' });  // Type-safe partial updates
store.setState({ count: store.getState().count + 1 });
```

---

## 💡 Pro Tips

1. **Let TypeScript infer** when possible - don't over-annotate
2. **Use constraints** to get better type checking inside your function
3. **Use `keyof`** for object key access
4. **Default parameters** for commonly used types
5. **Name type parameters** meaningfully: `T` for Type, `K` for Key, `V` for Value, `E` for Element

---

## ⚠️ Common Mistakes

### ❌ Forgetting constraints
```typescript
// Won't work - T might not have 'length'
function badGetLength<T>(item: T): number {
    // return item.length;  // ❌ Error!
    return 0;
}

// ✓ Add constraint
function goodGetLength<T extends { length: number }>(item: T): number {
    return item.length;
}
```

### ❌ Over-complicating with generics
```typescript
// Too complex for what it does
function identity<T extends string | number | boolean>(value: T): T {
    return value;
}

// Just use union type
function identity(value: string | number | boolean) {
    return value;
}
```

---

## ✅ Try It Yourself

### Exercise 1: Generic Array Functions

```typescript
// Implement these generic functions:

// 1. Returns the last element of an array
function last<T>(arr: T[]): T | undefined {
    // Your code
}

// 2. Removes duplicates from an array
function unique<T>(arr: T[]): T[] {
    // Your code
}

// 3. Groups array elements by a key function
function groupBy<T, K extends string | number>(
    arr: T[], 
    keyFn: (item: T) => K
): Record<K, T[]> {
    // Your code
}
```

### Exercise 2: Generic Repository

```typescript
// Create a generic Repository class that:
// - Stores items of type T
// - Has add(item: T), remove(id), find(id), getAll() methods
// - Constraint: T must have an 'id' property

interface HasId {
    id: number | string;
}

class Repository<T extends HasId> {
    // Your code
}
```

---

## 🏆 Checkpoint

Before moving on, make sure you can:
- [ ] Create generic functions with type parameters
- [ ] Build generic interfaces and type aliases
- [ ] Implement generic classes
- [ ] Apply constraints with `extends` and `keyof`
- [ ] Use multiple type parameters
- [ ] Set default type parameters

---

## 🎉 Module Complete!

Congratulations! You've completed TypeScript Intermediate! 🎊

You now understand:
- ✅ Interfaces vs Type Aliases
- ✅ Classes with access modifiers
- ✅ Generics

---

## 📚 What's Next?

Ready for advanced TypeScript mastery!

**Next up**: [Utility Types](../06-TypeScript-Advanced/01-Utility-Types.md)

You're almost at the finish line! 🏁

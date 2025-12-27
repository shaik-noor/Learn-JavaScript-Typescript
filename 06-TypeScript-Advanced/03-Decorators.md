# 🎨 Decorators

> 💡 **Why Decorators?** Decorators let you add behavior to classes and methods without modifying their code directly. They're used heavily in frameworks like Angular and NestJS for dependency injection, routing, and more!

---

## 🎯 Learning Objectives

By the end of this lesson, you will be able to:
- Understand what decorators are and how they work
- Create class decorators
- Build method and property decorators
- Create decorator factories
- Combine multiple decorators

---

## ⏱️ Estimated Time: 40 minutes

---

## ⚙️ Setup: Enabling Decorators

Decorators are experimental in TypeScript. Enable them in `tsconfig.json`:

```json
{
  "compilerOptions": {
    "experimentalDecorators": true,
    "emitDecoratorMetadata": true  // Optional, for reflection
  }
}
```

---

## 🎓 What Are Decorators?

Decorators are special functions that can modify or enhance:
- **Classes**
- **Methods**
- **Properties**
- **Parameters**
- **Accessors** (getters/setters)

They use the `@decorator` syntax placed before the item being decorated.

```typescript
@classDecorator
class MyClass {
    @propertyDecorator
    myProperty: string;
    
    @methodDecorator
    myMethod(@parameterDecorator arg: string) {
        // ...
    }
}
```

---

## 🏗️ Class Decorators

A class decorator receives the class constructor and can modify or replace it.

### Basic Class Decorator

```typescript
function Logger(constructor: Function) {
    console.log(`Creating instance of: ${constructor.name}`);
}

@Logger
class User {
    constructor(public name: string) {
        console.log("User constructor called");
    }
}

const user = new User("Alice");
// Output:
// "Creating instance of: User"
// "User constructor called"
```

### Modifying a Class

```typescript
function AddTimestamp<T extends { new (...args: any[]): {} }>(constructor: T) {
    return class extends constructor {
        createdAt = new Date();
    };
}

@AddTimestamp
class Article {
    constructor(public title: string) {}
}

const article = new Article("TypeScript Decorators") as Article & { createdAt: Date };
console.log(article.title);      // "TypeScript Decorators"
console.log(article.createdAt);  // Current date
```

### Decorator Factory (With Parameters)

A decorator factory is a function that returns a decorator:

```typescript
function Component(options: { selector: string; template: string }) {
    return function <T extends { new (...args: any[]): {} }>(constructor: T) {
        return class extends constructor {
            selector = options.selector;
            template = options.template;
        };
    };
}

@Component({
    selector: "app-user",
    template: "<div>User Component</div>"
})
class UserComponent {
    name = "User";
}

const comp = new UserComponent() as UserComponent & { selector: string; template: string };
console.log(comp.selector);   // "app-user"
console.log(comp.template);   // "<div>User Component</div>"
```

---

## 📝 Method Decorators

Method decorators can modify or replace method behavior.

### Basic Method Decorator

```typescript
function Log(
    target: any,                      // Prototype of the class (or constructor for static)
    propertyKey: string,              // Method name
    descriptor: PropertyDescriptor    // Property descriptor
) {
    const originalMethod = descriptor.value;
    
    descriptor.value = function (...args: any[]) {
        console.log(`Calling ${propertyKey} with args:`, args);
        const result = originalMethod.apply(this, args);
        console.log(`${propertyKey} returned:`, result);
        return result;
    };
    
    return descriptor;
}

class Calculator {
    @Log
    add(a: number, b: number): number {
        return a + b;
    }
}

const calc = new Calculator();
calc.add(5, 3);
// Output:
// "Calling add with args: [5, 3]"
// "add returned: 8"
```

### Performance Timing Decorator

```typescript
function Measure(
    target: any,
    propertyKey: string,
    descriptor: PropertyDescriptor
) {
    const originalMethod = descriptor.value;
    
    descriptor.value = function (...args: any[]) {
        const start = performance.now();
        const result = originalMethod.apply(this, args);
        const end = performance.now();
        
        console.log(`${propertyKey} took ${(end - start).toFixed(2)}ms`);
        return result;
    };
    
    return descriptor;
}

class DataProcessor {
    @Measure
    processData(items: number[]): number {
        // Simulate heavy processing
        return items.reduce((sum, n) => sum + n, 0);
    }
}
```

### Method Decorator Factory

```typescript
function Debounce(delay: number) {
    return function (
        target: any,
        propertyKey: string,
        descriptor: PropertyDescriptor
    ) {
        let timeoutId: NodeJS.Timeout;
        const originalMethod = descriptor.value;
        
        descriptor.value = function (...args: any[]) {
            clearTimeout(timeoutId);
            timeoutId = setTimeout(() => {
                originalMethod.apply(this, args);
            }, delay);
        };
        
        return descriptor;
    };
}

class SearchController {
    @Debounce(300)
    search(query: string) {
        console.log(`Searching for: ${query}`);
        // API call here
    }
}
```

---

## 🏠 Property Decorators

Property decorators can observe or modify property definitions.

```typescript
function Required(target: any, propertyKey: string) {
    let value: any;
    
    const getter = function () {
        return value;
    };
    
    const setter = function (newVal: any) {
        if (newVal === undefined || newVal === null || newVal === "") {
            throw new Error(`${propertyKey} is required!`);
        }
        value = newVal;
    };
    
    Object.defineProperty(target, propertyKey, {
        get: getter,
        set: setter,
        enumerable: true,
        configurable: true
    });
}

class User {
    @Required
    name!: string;
    
    email?: string;
}

const user = new User();
// user.name = "";  // ❌ Error: name is required!
user.name = "Alice";  // ✓ OK
```

### Validation Decorator Factory

```typescript
function MinLength(min: number) {
    return function (target: any, propertyKey: string) {
        let value: string;
        
        Object.defineProperty(target, propertyKey, {
            get: () => value,
            set: (newVal: string) => {
                if (newVal.length < min) {
                    throw new Error(
                        `${propertyKey} must be at least ${min} characters`
                    );
                }
                value = newVal;
            }
        });
    };
}

function MaxLength(max: number) {
    return function (target: any, propertyKey: string) {
        let value: string;
        
        Object.defineProperty(target, propertyKey, {
            get: () => value,
            set: (newVal: string) => {
                if (newVal.length > max) {
                    throw new Error(
                        `${propertyKey} must be at most ${max} characters`
                    );
                }
                value = newVal;
            }
        });
    };
}

class Form {
    @MinLength(3)
    @MaxLength(20)
    username!: string;
}
```

---

## 📨 Parameter Decorators

Less common, but useful for metadata and dependency injection.

```typescript
function LogParameter(
    target: any,
    methodName: string,
    parameterIndex: number
) {
    console.log(`Parameter ${parameterIndex} of ${methodName} is decorated`);
}

class Service {
    greet(@LogParameter name: string) {
        return `Hello, ${name}!`;
    }
}
```

---

## 🔄 Decorator Execution Order

Multiple decorators execute in a specific order:

```typescript
function First() {
    console.log("First factory");
    return function (target: any, propertyKey: string, descriptor: PropertyDescriptor) {
        console.log("First decorator");
    };
}

function Second() {
    console.log("Second factory");
    return function (target: any, propertyKey: string, descriptor: PropertyDescriptor) {
        console.log("Second decorator");
    };
}

class Example {
    @First()
    @Second()
    method() {}
}

// Output:
// "First factory"     (factories top to bottom)
// "Second factory"
// "Second decorator"  (decorators bottom to top)
// "First decorator"
```

**Rules:**
1. Decorator factories are evaluated **top to bottom**
2. Decorators are applied **bottom to top**

---

## 🛠️ Real-World Example: Validation Framework

```typescript
// Metadata storage
const validators: Map<string, Map<string, ((value: any) => boolean)[]>> = new Map();

// Register validator
function registerValidator(
    className: string,
    property: string,
    validator: (value: any) => boolean
) {
    if (!validators.has(className)) {
        validators.set(className, new Map());
    }
    const classValidators = validators.get(className)!;
    
    if (!classValidators.has(property)) {
        classValidators.set(property, []);
    }
    classValidators.get(property)!.push(validator);
}

// Decorator factories
function IsNotEmpty(target: any, propertyKey: string) {
    registerValidator(
        target.constructor.name,
        propertyKey,
        (value) => value !== null && value !== undefined && value !== ""
    );
}

function IsEmail(target: any, propertyKey: string) {
    registerValidator(
        target.constructor.name,
        propertyKey,
        (value) => typeof value === "string" && value.includes("@")
    );
}

function Min(minValue: number) {
    return function (target: any, propertyKey: string) {
        registerValidator(
            target.constructor.name,
            propertyKey,
            (value) => typeof value === "number" && value >= minValue
        );
    };
}

// Validation function
function validate(obj: any): boolean {
    const className = obj.constructor.name;
    const classValidators = validators.get(className);
    
    if (!classValidators) return true;
    
    for (const [property, propertyValidators] of classValidators) {
        const value = obj[property];
        for (const validator of propertyValidators) {
            if (!validator(value)) {
                console.error(`Validation failed for ${property}`);
                return false;
            }
        }
    }
    return true;
}

// Usage
class CreateUserDto {
    @IsNotEmpty
    name!: string;
    
    @IsEmail
    email!: string;
    
    @Min(0)
    age!: number;
}

const user = new CreateUserDto();
user.name = "Alice";
user.email = "alice@mail.com";
user.age = 25;

console.log(validate(user));  // true

user.email = "invalid";
console.log(validate(user));  // false
```

---

## 💡 Pro Tips

1. **Decorator factories** give you flexibility with parameters
2. **Remember execution order** - factories top-down, decorators bottom-up
3. **Use metadata** for complex frameworks (with `reflect-metadata`)
4. **Keep decorators focused** - One decorator, one responsibility
5. **Test decorators** independently

---

## ⚠️ Common Mistakes

### ❌ Forgetting to enable decorators
```json
// tsconfig.json MUST have:
"experimentalDecorators": true
```

### ❌ Wrong decorator signature
```typescript
// Method decorator MUST have these parameters
function MyDecorator(
    target: any,           // Required
    propertyKey: string,   // Required
    descriptor: PropertyDescriptor  // Required for methods
) { }
```

---

## ✅ Try It Yourself

### Exercise: Create a Cache Decorator

```typescript
// Create a decorator that caches method results

function Cache(ttlMs: number) {
    // Return a method decorator that:
    // 1. Stores results in a Map with args as key
    // 2. Returns cached result if called with same args within TTL
    // 3. Clears cache entry after TTL expires
}

class ApiService {
    @Cache(5000)
    async fetchUser(id: number): Promise<{ id: number; name: string }> {
        console.log("Fetching user...");
        return { id, name: "Alice" };
    }
}
```

---

## 🏆 Checkpoint

Before completing the course, make sure you can:
- [ ] Create class decorators
- [ ] Build method decorators with factories
- [ ] Apply property decorators
- [ ] Understand decorator execution order
- [ ] Combine multiple decorators

---

## 🎉 CONGRATULATIONS! 🎉

You've completed the entire JavaScript & TypeScript course! 🏆

### What You've Mastered:

**JavaScript:**
- ✅ Variables, Types, and Operators
- ✅ Control Flow and Functions
- ✅ Arrays, Objects, and DOM Manipulation
- ✅ Modern ES6+ Features
- ✅ Async Programming (Promises, async/await)
- ✅ Closures and Scope
- ✅ Prototypes and Classes
- ✅ The Event Loop

**TypeScript:**
- ✅ Setup and Configuration
- ✅ Basic and Advanced Types
- ✅ Interfaces and Type Aliases
- ✅ Classes with Access Modifiers
- ✅ Generics
- ✅ Utility Types
- ✅ Mapped and Conditional Types
- ✅ Decorators

---

## 🚀 What's Next?

Now it's time to put your skills to work!

### Capstone Projects (Coming Soon!)

1. **Quiz App** (JavaScript) - Practice DOM and events
2. **Task Manager** (TypeScript) - Apply interfaces and generics
3. **Notes App** (Full Stack) - Combine everything!

### Keep Learning

- Build your own projects
- Contribute to open source
- Explore frameworks (React, Vue, Angular, NestJS)
- Learn testing (Jest, Vitest)
- Try Node.js for backend

---

**You did it! You're now a JavaScript & TypeScript developer! 🎊**

*"The expert in anything was once a beginner."* — Helen Hayes

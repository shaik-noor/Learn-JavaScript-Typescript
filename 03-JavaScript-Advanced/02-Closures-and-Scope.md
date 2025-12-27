# 🔒 Closures & Scope

> 💡 **Why This Matters**: Closures are one of JavaScript's most powerful features. They enable data privacy, function factories, and are fundamental to how modern JavaScript patterns work. Understanding closures will level up your JavaScript expertise!

---

## 🎯 Learning Objectives

By the end of this lesson, you will be able to:
- Understand lexical scope and the scope chain
- Explain what a closure is and how it works
- Create private variables using closures
- Build function factories
- Implement practical patterns like debounce and memoization

---

## ⏱️ Estimated Time: 45 minutes

---

## 🎯 Understanding Scope

**Scope** determines where variables are accessible in your code.

### Types of Scope

```javascript
// 1. GLOBAL SCOPE - Accessible everywhere
const globalVar = "I'm global!";

function myFunction() {
    // 2. FUNCTION SCOPE - Accessible only within the function
    const functionVar = "I'm in a function!";
    
    if (true) {
        // 3. BLOCK SCOPE - Accessible only within the block {}
        const blockVar = "I'm in a block!";
        let anotherBlock = "Me too!";
        
        console.log(blockVar);      // ✅ Works
        console.log(functionVar);   // ✅ Works (outer scope)
        console.log(globalVar);     // ✅ Works (global scope)
    }
    
    // console.log(blockVar);  // ❌ Error! Not accessible
    console.log(functionVar);     // ✅ Works
}

// console.log(functionVar);  // ❌ Error! Not accessible
console.log(globalVar);        // ✅ Works
```

### Visual Scope Chain

```
┌───────────────────────────────────────────────────┐
│ GLOBAL SCOPE                                      │
│   const globalVar = "global"                      │
│                                                   │
│   ┌───────────────────────────────────────────┐   │
│   │ FUNCTION SCOPE (myFunction)               │   │
│   │   const functionVar = "function"          │   │
│   │                                           │   │
│   │   ┌───────────────────────────────────┐   │   │
│   │   │ BLOCK SCOPE (if block)            │   │   │
│   │   │   const blockVar = "block"        │   │   │
│   │   │                                   │   │   │
│   │   │   Can access: blockVar ✅         │   │   │
│   │   │               functionVar ✅       │   │   │
│   │   │               globalVar ✅         │   │   │
│   │   └───────────────────────────────────┘   │   │
│   │                                           │   │
│   │   Can access: functionVar ✅              │   │
│   │               globalVar ✅                │   │
│   │               blockVar ❌                 │   │
│   └───────────────────────────────────────────┘   │
│                                                   │
│   Can access: globalVar ✅                        │
│               functionVar ❌                      │
└───────────────────────────────────────────────────┘
```

---

## 🔗 Lexical Scope

JavaScript uses **lexical (static) scope** - scope is determined by where functions are **written** in the code, not where they are **called**.

```javascript
const name = "Global Alice";

function outer() {
    const name = "Outer Bob";
    
    function inner() {
        // 'name' is looked up where inner() was DEFINED, not called
        console.log(name);  // "Outer Bob" (not "Global Alice")
    }
    
    return inner;
}

const myInner = outer();
myInner();  // "Outer Bob" - Looks up scope chain from definition
```

---

## 🔒 What is a Closure?

> **A closure is a function that remembers the variables from its outer scope, even after the outer function has finished executing.**

```javascript
function createCounter() {
    let count = 0;  // This variable is "enclosed"
    
    return function() {
        count++;
        return count;
    };
}

const counter = createCounter();

console.log(counter());  // 1
console.log(counter());  // 2
console.log(counter());  // 3

// The inner function still has access to 'count'
// even though createCounter() has finished!

// Each call creates a new closure with its own 'count'
const counter2 = createCounter();
console.log(counter2());  // 1 (fresh counter!)
```

### Closure Visualization

```
createCounter() returns:
┌───────────────────────────────────────┐
│  Closure                              │
│  ┌─────────────────────────────────┐  │
│  │  Environment Record             │  │
│  │    count: 0 → 1 → 2 → 3...      │  │
│  └─────────────────────────────────┘  │
│                                       │
│  function() { count++; return count; }│
└───────────────────────────────────────┘
```

---

## 🔐 Private Variables

Closures enable true private data - a key pattern in JavaScript!

```javascript
function createBankAccount(initialBalance) {
    // Private variable - cannot be accessed directly
    let balance = initialBalance;
    
    // Private function
    function validateAmount(amount) {
        return typeof amount === 'number' && amount > 0;
    }
    
    // Public interface (returned object)
    return {
        deposit(amount) {
            if (!validateAmount(amount)) {
                return "Invalid amount";
            }
            balance += amount;
            return `Deposited $${amount}. New balance: $${balance}`;
        },
        
        withdraw(amount) {
            if (!validateAmount(amount)) {
                return "Invalid amount";
            }
            if (amount > balance) {
                return "Insufficient funds";
            }
            balance -= amount;
            return `Withdrew $${amount}. New balance: $${balance}`;
        },
        
        getBalance() {
            return `Balance: $${balance}`;
        }
    };
}

const account = createBankAccount(1000);

console.log(account.getBalance());    // "Balance: $1000"
console.log(account.deposit(500));    // "Deposited $500. New balance: $1500"
console.log(account.withdraw(200));   // "Withdrew $200. New balance: $1300"

// Cannot access balance directly!
console.log(account.balance);         // undefined
// account.balance = 1000000;         // Does nothing, real balance unchanged
```

---

## 🏭 Function Factories

Create specialized functions using closures:

```javascript
// Multiplier factory
function createMultiplier(multiplier) {
    return function(number) {
        return number * multiplier;
    };
}

const double = createMultiplier(2);
const triple = createMultiplier(3);
const tenX = createMultiplier(10);

console.log(double(5));   // 10
console.log(triple(5));   // 15
console.log(tenX(5));     // 50

// Greeting factory
function createGreeter(greeting) {
    return function(name) {
        return `${greeting}, ${name}!`;
    };
}

const sayHello = createGreeter("Hello");
const sayHi = createGreeter("Hi there");
const sayWelcome = createGreeter("Welcome");

console.log(sayHello("Alice"));     // "Hello, Alice!"
console.log(sayWelcome("Bob"));     // "Welcome, Bob!"
```

---

## 🎛️ Practical Patterns with Closures

### 1. Memoization (Caching)

Cache expensive function results:

```javascript
function memoize(fn) {
    const cache = {};  // Closure remembers this cache
    
    return function(...args) {
        const key = JSON.stringify(args);
        
        if (cache[key] !== undefined) {
            console.log("Returning cached value");
            return cache[key];
        }
        
        console.log("Computing new value");
        const result = fn(...args);
        cache[key] = result;
        return result;
    };
}

// Expensive calculation (simulated)
function slowFibonacci(n) {
    if (n <= 1) return n;
    return slowFibonacci(n - 1) + slowFibonacci(n - 2);
}

const fastFibonacci = memoize(slowFibonacci);

console.log(fastFibonacci(40));  // Computing... (slow first time)
console.log(fastFibonacci(40));  // Returning cached (instant!)
```

### 2. Debounce

Wait for user to stop typing before doing something:

```javascript
function debounce(fn, delay) {
    let timeoutId;  // Closure remembers this
    
    return function(...args) {
        clearTimeout(timeoutId);  // Cancel previous timer
        
        timeoutId = setTimeout(() => {
            fn.apply(this, args);
        }, delay);
    };
}

// Usage - only searches after user stops typing for 300ms
const searchInput = document.querySelector('#search');
const debouncedSearch = debounce((query) => {
    console.log(`Searching for: ${query}`);
    // Make API call here
}, 300);

searchInput.addEventListener('input', (e) => {
    debouncedSearch(e.target.value);
});
```

### 3. Throttle

Limit how often a function can run:

```javascript
function throttle(fn, limit) {
    let inThrottle;  // Closure remembers this
    
    return function(...args) {
        if (!inThrottle) {
            fn.apply(this, args);
            inThrottle = true;
            
            setTimeout(() => {
                inThrottle = false;
            }, limit);
        }
    };
}

// Usage - only run once per 100ms during scroll
const throttledScroll = throttle(() => {
    console.log("Scroll position:", window.scrollY);
}, 100);

window.addEventListener('scroll', throttledScroll);
```

### 4. Once Function

Function that can only be called once:

```javascript
function once(fn) {
    let called = false;
    let result;
    
    return function(...args) {
        if (!called) {
            called = true;
            result = fn.apply(this, args);
        }
        return result;
    };
}

const initialize = once(() => {
    console.log("Initializing app...");
    return "Initialized!";
});

console.log(initialize());  // "Initializing app..." → "Initialized!"
console.log(initialize());  // "Initialized!" (no log, returns cached)
console.log(initialize());  // "Initialized!" (still cached)
```

---

## 🔄 The Classic Loop Problem

A famous interview question and closure pitfall:

```javascript
// ❌ The Problem
for (var i = 0; i < 3; i++) {
    setTimeout(() => {
        console.log(i);  // Logs: 3, 3, 3 (not 0, 1, 2!)
    }, 100);
}

// Why? By the time setTimeout runs, the loop is done and i = 3
```

### Solutions:

```javascript
// ✅ Solution 1: Use let (creates new scope each iteration)
for (let i = 0; i < 3; i++) {
    setTimeout(() => {
        console.log(i);  // 0, 1, 2 ✓
    }, 100);
}

// ✅ Solution 2: IIFE (Immediately Invoked Function Expression)
for (var i = 0; i < 3; i++) {
    ((j) => {
        setTimeout(() => {
            console.log(j);  // 0, 1, 2 ✓
        }, 100);
    })(i);  // Pass current i as j
}

// ✅ Solution 3: Closure with factory function
for (var i = 0; i < 3; i++) {
    setTimeout(((j) => () => console.log(j))(i), 100);  // 0, 1, 2 ✓
}
```

---

## 💡 Pro Tips

1. **Use `let` in loops** - It creates a new binding each iteration
2. **Closures remember references** - Not values at the time of creation
3. **Be mindful of memory** - Closures keep their environment alive
4. **Use closures for encapsulation** - Create private data and methods
5. **Understand the scope chain** - It's key to debugging closure issues

---

## ⚠️ Common Mistakes

### ❌ Expecting Immediate Value Capture
```javascript
for (var i = 0; i < 3; i++) {
    buttons[i].addEventListener('click', () => {
        console.log(`Button ${i} clicked`);  // Always logs last value!
    });
}

// Fix: Use let or IIFE
```

### ❌ Memory Leaks from Unused Closures
```javascript
function setup() {
    const hugeArray = new Array(1000000).fill('data');
    
    return function() {
        // If you don't actually need hugeArray,
        // it still stays in memory!
        console.log("Hello");
    };
}
```

---

## ✅ Try It Yourself

### Exercise 1: Counter with Reset
Create a counter with increment, decrement, and reset:

```javascript
function createAdvancedCounter(initial = 0) {
    // Your code here
    // Return object with: increment(), decrement(), reset(), getValue()
}

const counter = createAdvancedCounter(10);
console.log(counter.getValue());   // 10
counter.increment();
counter.increment();
console.log(counter.getValue());   // 12
counter.decrement();
console.log(counter.getValue());   // 11
counter.reset();
console.log(counter.getValue());   // 10
```

### Exercise 2: Rate Limiter
Create a function that limits calls to once per N seconds:

```javascript
function createRateLimiter(limitMs) {
    // Your code here
    // Return a function that:
    // - Returns true if allowed to proceed
    // - Returns false if rate limited
}

const limiter = createRateLimiter(1000);  // 1 second limit
console.log(limiter());  // true
console.log(limiter());  // false (too soon!)
// Wait 1 second...
console.log(limiter());  // true
```

---

## 🧪 Mini-Project: Module Pattern

Create a complete module using closures:

```javascript
const UserModule = (function() {
    // Private data
    const users = [];
    let nextId = 1;
    
    // Private functions
    function findUserIndex(id) {
        return users.findIndex(user => user.id === id);
    }
    
    function generateId() {
        return nextId++;
    }
    
    // Public API
    return {
        add(name, email) {
            const user = {
                id: generateId(),
                name,
                email,
                createdAt: new Date()
            };
            users.push(user);
            return user;
        },
        
        remove(id) {
            const index = findUserIndex(id);
            if (index === -1) return null;
            return users.splice(index, 1)[0];
        },
        
        find(id) {
            return users.find(user => user.id === id) || null;
        },
        
        getAll() {
            return [...users];  // Return copy to prevent direct modification
        },
        
        count() {
            return users.length;
        }
    };
})();

// Usage
console.log(UserModule.add("Alice", "alice@mail.com"));
console.log(UserModule.add("Bob", "bob@mail.com"));
console.log(UserModule.count());   // 2
console.log(UserModule.getAll());

// Cannot access private data!
console.log(UserModule.users);     // undefined
console.log(UserModule.nextId);    // undefined
```

---

## 🏆 Checkpoint

Before moving on, make sure you can:
- [ ] Explain the scope chain
- [ ] Define what a closure is
- [ ] Create private variables using closures
- [ ] Build function factories
- [ ] Implement debounce and memoization
- [ ] Explain the classic loop problem and its solutions

---

## 📚 What's Next?

Now let's understand how JavaScript objects really work under the hood!

**Next up**: [Prototypes & Classes](./03-Prototypes-Classes.md)

# 🧩 Functions (Basics)

> 💡 **Why This Matters**: Functions are the building blocks of any program. They let you write code once and use it many times. Think of them as recipes - define it once, cook it whenever needed!

---

## 🎯 Learning Objectives

By the end of this lesson, you will be able to:
- Create functions using declarations, expressions, and arrow syntax
- Pass data into functions with parameters
- Return values from functions
- Understand the difference between parameters and arguments
- Use default and rest parameters

---

## ⏱️ Estimated Time: 45 minutes

---

## 🤔 What is a Function?

A function is a reusable block of code that performs a specific task.

```
        ┌──────────────────────────────────┐
        │          FUNCTION                │
        │                                  │
INPUT ──▶   [Process the input]    ──▶ OUTPUT
        │                                  │
        └──────────────────────────────────┘
```

**Real-world analogy**: A coffee machine
- **Input**: Water + Coffee beans
- **Process**: Brew coffee
- **Output**: Delicious coffee ☕

---

## 📝 Three Ways to Create Functions

### 1️⃣ Function Declaration

The classic way. Gets "hoisted" (can be called before it's defined).

```javascript
// Define the function
function greet(name) {
    return `Hello, ${name}!`;
}

// Call (use) the function
console.log(greet("Alice"));  // "Hello, Alice!"
console.log(greet("Bob"));    // "Hello, Bob!"
```

### 2️⃣ Function Expression

Stored in a variable. NOT hoisted.

```javascript
const greet = function(name) {
    return `Hello, ${name}!`;
};

console.log(greet("Charlie"));  // "Hello, Charlie!"
```

### 3️⃣ Arrow Function (ES6) ⭐

Modern, concise syntax. Best for short functions.

```javascript
// Full syntax
const greet = (name) => {
    return `Hello, ${name}!`;
};

// Short syntax (for single expressions)
const greet = name => `Hello, ${name}!`;

// Multiple parameters need parentheses
const add = (a, b) => a + b;

// No parameters need empty parentheses
const sayHi = () => "Hi!";

console.log(greet("Diana"));  // "Hello, Diana!"
console.log(add(5, 3));       // 8
console.log(sayHi());         // "Hi!"
```

---

## 📥 Parameters vs Arguments

Often confused, but there's a difference!

```javascript
//                  Parameters (placeholders)
//                        ↓     ↓
function multiply(a, b) {
    return a * b;
}

//                Arguments (actual values)
//                    ↓    ↓
const result = multiply(5, 3);  // 15
```

- **Parameters**: Variables listed in the function definition
- **Arguments**: Actual values passed when calling the function

---

## 📤 Return Values

Functions can send data back.

```javascript
function calculateTax(amount, taxRate) {
    const tax = amount * taxRate;
    return tax;  // Sends this value back
}

const myTax = calculateTax(100, 0.08);
console.log(`Tax: $${myTax}`);  // "Tax: $8"

// You can use returned values directly
console.log(calculateTax(50, 0.1) + calculateTax(30, 0.1));  // 8
```

### ⚠️ No Return = `undefined`

```javascript
function noReturn() {
    console.log("I don't return anything");
    // No return statement
}

const result = noReturn();
console.log(result);  // undefined
```

### 💡 Early Returns

Return immediately when a condition is met.

```javascript
function checkAge(age) {
    if (age < 0) {
        return "Invalid age";  // Exits function immediately
    }
    if (age < 18) {
        return "Minor";
    }
    return "Adult";
}

console.log(checkAge(-5));  // "Invalid age"
console.log(checkAge(15));  // "Minor"
console.log(checkAge(25));  // "Adult"
```

---

## 🎯 Default Parameters

Provide fallback values when arguments aren't passed.

```javascript
function greet(name = "Guest", greeting = "Hello") {
    return `${greeting}, ${name}!`;
}

console.log(greet());                    // "Hello, Guest!"
console.log(greet("Alice"));             // "Hello, Alice!"
console.log(greet("Bob", "Welcome"));    // "Welcome, Bob!"
```

### 💡 Real-World Example: API Options

```javascript
function fetchData(url, method = "GET", timeout = 5000) {
    console.log(`Fetching from ${url}`);
    console.log(`Method: ${method}, Timeout: ${timeout}ms`);
}

fetchData("api.example.com");                    // Uses defaults
fetchData("api.example.com", "POST");            // Custom method
fetchData("api.example.com", "POST", 10000);     // All custom
```

---

## 📦 Rest Parameters

Collect multiple arguments into an array.

```javascript
function sum(...numbers) {
    let total = 0;
    for (const num of numbers) {
        total += num;
    }
    return total;
}

console.log(sum(1, 2));           // 3
console.log(sum(1, 2, 3, 4, 5));  // 15

// Mix with regular parameters
function introduce(greeting, ...names) {
    return `${greeting} ${names.join(" and ")}!`;
}

console.log(introduce("Hello", "Alice", "Bob", "Charlie"));
// "Hello Alice and Bob and Charlie!"
```

---

## 🔄 Functions as First-Class Citizens

In JavaScript, functions are values! You can:

### Pass Functions as Arguments (Callbacks)

```javascript
function processNumber(num, callback) {
    return callback(num);
}

const double = n => n * 2;
const square = n => n * n;

console.log(processNumber(5, double));  // 10
console.log(processNumber(5, square));  // 25
```

### Return Functions from Functions

```javascript
function createMultiplier(multiplier) {
    return function(number) {
        return number * multiplier;
    };
}

const double = createMultiplier(2);
const triple = createMultiplier(3);

console.log(double(5));   // 10
console.log(triple(5));   // 15
```

---

## 📍 Scope Basics

Variables declared inside a function are only accessible inside it.

```javascript
function myFunction() {
    const localVar = "I'm local";
    console.log(localVar);  // Works fine
}

myFunction();
// console.log(localVar);  // ❌ Error! localVar is not defined

// But functions can access outer variables
const globalVar = "I'm global";

function readGlobal() {
    console.log(globalVar);  // ✅ Works!
}

readGlobal();  // "I'm global"
```

---

## 💡 Pro Tips

1. **Keep functions small** - Each function should do ONE thing well
2. **Use descriptive names** - `calculateTax` not `calc` or `doStuff`
3. **Use arrow functions** for simple, short functions
4. **Always return something** if the function should produce a value
5. **Use default parameters** instead of checking for undefined

---

## ⚠️ Common Mistakes to Avoid

### ❌ Mistake 1: Forgetting Return
```javascript
// Wrong
function add(a, b) {
    a + b;  // Calculates but doesn't return!
}

// Correct
function add(a, b) {
    return a + b;
}
```

### ❌ Mistake 2: Arrow Function with Curly Braces
```javascript
// Wrong (returns undefined!)
const add = (a, b) => { a + b };

// Correct options
const add = (a, b) => a + b;  // Implicit return
const add = (a, b) => { return a + b; };  // Explicit return
```

### ❌ Mistake 3: Calling Instead of Passing
```javascript
// Wrong - this CALLS the function immediately
setTimeout(doSomething(), 1000);

// Correct - this PASSES the function
setTimeout(doSomething, 1000);
```

---

## ✅ Try It Yourself

### Exercise 1: Temperature Converter
Create functions to convert temperatures:

```javascript
function celsiusToFahrenheit(celsius) {
    // Formula: (celsius * 9/5) + 32
    // Your code here
}

function fahrenheitToCelsius(fahrenheit) {
    // Formula: (fahrenheit - 32) * 5/9
    // Your code here
}

console.log(celsiusToFahrenheit(0));    // 32
console.log(celsiusToFahrenheit(100));  // 212
console.log(fahrenheitToCelsius(32));   // 0
console.log(fahrenheitToCelsius(98.6)); // 37
```

### Exercise 2: String Utilities
Create these string helper functions:

```javascript
// Returns the word with first letter capitalized
const capitalize = word => ____;

// Returns true if the string is a palindrome
const isPalindrome = str => ____;

console.log(capitalize("hello"));        // "Hello"
console.log(isPalindrome("racecar"));    // true
console.log(isPalindrome("hello"));      // false
```

### Exercise 3: Array Sum with Rest
Create a function that sums any number of arguments:

```javascript
const sum = (...numbers) => {
    // Your code here
};

console.log(sum(1, 2));           // 3
console.log(sum(1, 2, 3, 4, 5));  // 15
console.log(sum(10));             // 10
console.log(sum());               // 0
```

---

## 🧪 Mini-Project: Simple Calculator

Build a calculator with functions:

```javascript
// Basic operations
const add = (a, b) => a + b;
const subtract = (a, b) => a - b;
const multiply = (a, b) => a * b;
const divide = (a, b) => b !== 0 ? a / b : "Cannot divide by zero";

// Calculator function that uses the operations
function calculate(num1, num2, operation) {
    switch (operation) {
        case "+":
            return add(num1, num2);
        case "-":
            return subtract(num1, num2);
        case "*":
            return multiply(num1, num2);
        case "/":
            return divide(num1, num2);
        default:
            return "Invalid operation";
    }
}

// Test it!
console.log(calculate(10, 5, "+"));  // 15
console.log(calculate(10, 5, "-"));  // 5
console.log(calculate(10, 5, "*"));  // 50
console.log(calculate(10, 5, "/"));  // 2
console.log(calculate(10, 0, "/"));  // "Cannot divide by zero"
```

---

## 🎯 Challenge: Build a Timer Helper

Create a function that formats seconds into "MM:SS" format:

```javascript
function formatTime(totalSeconds) {
    // Your code here
    // Hint: Use Math.floor() and modulus
}

console.log(formatTime(0));    // "00:00"
console.log(formatTime(45));   // "00:45"
console.log(formatTime(60));   // "01:00"
console.log(formatTime(125));  // "02:05"
console.log(formatTime(3599)); // "59:59"
```

**Bonus**: Extend it to show hours too! "HH:MM:SS"

---

## 🏆 Checkpoint

Before moving on, make sure you can:
- [ ] Create functions using all three syntaxes
- [ ] Use parameters and return values
- [ ] Explain the difference between parameters and arguments
- [ ] Use default parameters
- [ ] Use rest parameters with `...`
- [ ] Pass functions as arguments (callbacks)

---

## 🎉 Module Complete!

Congratulations! You've finished JavaScript Basics! 🎊

You now understand:
- ✅ Variables and data types
- ✅ Operators
- ✅ Control flow
- ✅ Functions

---

## 📚 What's Next?

Ready to level up? Time for JavaScript Intermediate!

**Next up**: [Arrays & Array Methods](../02-JavaScript-Intermediate/01-Arrays.md)

You're doing amazing! Keep pushing forward! 🚀

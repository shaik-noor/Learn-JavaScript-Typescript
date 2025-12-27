# ➕ Operators

> 💡 **Why This Matters**: Operators are the verbs of programming - they make things happen! Every calculation, comparison, and decision uses operators.

---

## 🎯 Learning Objectives

By the end of this lesson, you will be able to:
- Perform arithmetic calculations
- Compare values correctly (and avoid the `==` trap!)
- Combine conditions with logical operators
- Use assignment shortcuts

---

## ⏱️ Estimated Time: 30 minutes

---

## 🧮 Arithmetic Operators

The math operators you already know, plus a few extras!

```javascript
const a = 10;
const b = 3;

console.log(a + b);  // 13  Addition
console.log(a - b);  // 7   Subtraction
console.log(a * b);  // 30  Multiplication
console.log(a / b);  // 3.333...  Division
console.log(a % b);  // 1   Modulus (remainder)
console.log(a ** b); // 1000 Exponentiation (10³)
```

### 🔍 The Modulus Operator `%`

Returns the **remainder** after division. Super useful!

```javascript
// Is a number even or odd?
console.log(10 % 2);  // 0 (even)
console.log(7 % 2);   // 1 (odd)

// Get last digit of a number
console.log(12345 % 10);  // 5

// Wrap around (useful for carousels, games)
const position = 7;
const maxItems = 5;
console.log(position % maxItems);  // 2 (wraps around)
```

### 🔢 Increment & Decrement

```javascript
let count = 5;

count++;    // Same as: count = count + 1
console.log(count);  // 6

count--;    // Same as: count = count - 1
console.log(count);  // 5

// Pre vs Post (interview favorite!)
let x = 5;
console.log(x++);  // 5 (returns, THEN increments)
console.log(x);    // 6

let y = 5;
console.log(++y);  // 6 (increments, THEN returns)
```

---

## ⚖️ Comparison Operators

Compare values - always returns `true` or `false`.

```javascript
const x = 10;
const y = 5;

console.log(x > y);   // true   Greater than
console.log(x < y);   // false  Less than
console.log(x >= 10); // true   Greater than or equal
console.log(x <= 5);  // false  Less than or equal
```

### ⚠️ Equality: `==` vs `===` (CRITICAL!)

This is one of the most common sources of bugs!

```javascript
// == Loose Equality (AVOID!)
// Only compares VALUES, ignores type
console.log(5 == "5");    // true  😱
console.log(0 == false);  // true  😱
console.log(null == undefined);  // true 😱
console.log("" == 0);     // true  😱

// === Strict Equality (USE THIS!)
// Compares BOTH value AND type
console.log(5 === "5");   // false ✅
console.log(0 === false); // false ✅
console.log(null === undefined);  // false ✅
```

> 🎯 **Golden Rule**: Always use `===` and `!==`. Never use `==` or `!=`.

### Inequality

```javascript
console.log(5 !== "5");   // true  (different types)
console.log(5 !== 5);     // false (same value and type)
```

---

## 🔀 Logical Operators

Combine multiple conditions.

### AND `&&` - Both Must Be True

```javascript
const hasID = true;
const isAdult = true;

// Both conditions must be true
console.log(hasID && isAdult);  // true

// Real-world example: Can enter a bar?
const age = 22;
const hasValidID = true;
const canEnter = age >= 21 && hasValidID;
console.log(canEnter);  // true
```

### OR `||` - At Least One Must Be True

```javascript
const isWeekend = false;
const isHoliday = true;

// At least one must be true
console.log(isWeekend || isHoliday);  // true

// Real-world example: Free shipping?
const cartTotal = 45;
const isPremiumMember = true;
const freeShipping = cartTotal >= 50 || isPremiumMember;
console.log(freeShipping);  // true
```

### NOT `!` - Inverts the Value

```javascript
const isLoggedIn = false;

console.log(!isLoggedIn);   // true
console.log(!!isLoggedIn);  // false (double NOT = original boolean)

// Real-world example
if (!isLoggedIn) {
    console.log("Please log in to continue");
}
```

### Short-Circuit Evaluation ⚡

JavaScript stops evaluating as soon as it knows the result!

```javascript
// && returns first falsy value, or last value if all truthy
const name = "" && "Default";  // "" (empty string is falsy)
const user = "Alice" && "Welcome!";  // "Welcome!" (both truthy)

// || returns first truthy value, or last value if all falsy
const username = "" || "Guest";  // "Guest"
const displayName = "Alice" || "Guest";  // "Alice"

// Real-world: Default values
const userInput = "";
const finalValue = userInput || "No input provided";
console.log(finalValue);  // "No input provided"
```

### Nullish Coalescing `??` (Modern JavaScript)

Only uses default for `null` or `undefined`, not other falsy values.

```javascript
const score = 0;

// Using || (treats 0 as falsy)
console.log(score || 100);  // 100 ❌ (we wanted 0!)

// Using ?? (only null/undefined)
console.log(score ?? 100);  // 0 ✅ (correct!)

// More examples
console.log(null ?? "default");      // "default"
console.log(undefined ?? "default"); // "default"
console.log(0 ?? "default");         // 0
console.log("" ?? "default");        // ""
console.log(false ?? "default");     // false
```

---

## 📝 Assignment Operators

Shortcuts for updating variables.

```javascript
let score = 100;

score += 10;   // Same as: score = score + 10  → 110
score -= 5;    // Same as: score = score - 5   → 105
score *= 2;    // Same as: score = score * 2   → 210
score /= 3;    // Same as: score = score / 3   → 70
score %= 15;   // Same as: score = score % 15  → 10

// Also works with strings!
let message = "Hello";
message += " World";  // "Hello World"
```

---

## ❓ Ternary Operator

A compact if/else in one line.

```javascript
// Syntax: condition ? valueIfTrue : valueIfFalse

const age = 20;
const status = age >= 18 ? "Adult" : "Minor";
console.log(status);  // "Adult"

// Real-world examples
const score = 75;
const grade = score >= 90 ? "A" : score >= 80 ? "B" : score >= 70 ? "C" : "F";

const cartItems = 0;
const message = cartItems === 0 ? "Cart is empty" : `${cartItems} items in cart`;

// With function calls
const isLoggedIn = true;
isLoggedIn ? console.log("Welcome!") : console.log("Please log in");
```

---

## 🔗 String Concatenation

Combine strings together.

```javascript
// Using + operator
const firstName = "John";
const lastName = "Doe";
const fullName = firstName + " " + lastName;  // "John Doe"

// Using template literals (BETTER!)
const greeting = `Hello, ${firstName} ${lastName}!`;
console.log(greeting);  // "Hello, John Doe!"

// With expressions
const price = 29.99;
const quantity = 3;
const receipt = `Total: $${price * quantity}`;  // "Total: $89.97"
```

---

## 💡 Pro Tips

1. **Always use `===`** for comparisons
2. Use **`??`** for default values when you need to keep `0`, `""`, or `false`
3. Use **ternary operators** for simple conditions only - don't nest too deeply
4. Remember **operator precedence**: `*` and `/` before `+` and `-`

---

## ⚠️ Common Mistakes to Avoid

### ❌ Mistake 1: Using `=` instead of `===`
```javascript
// Wrong (this ASSIGNS, doesn't compare!)
if (x = 5) { }  // Always true!

// Correct
if (x === 5) { }
```

### ❌ Mistake 2: Confusing `||` with `??`
```javascript
const value = 0;

// Wrong (if you want to keep 0)
const result = value || 10;  // 10

// Correct
const result = value ?? 10;  // 0
```

### ❌ Mistake 3: Not understanding truthy/falsy
```javascript
// These are FALSY (evaluate to false)
false, 0, "", null, undefined, NaN

// These are TRUTHY (evaluate to true)
true, 1, "hello", [], {}, -1, " "
```

---

## ✅ Try It Yourself

### Exercise 1: Calculator
Calculate the result:

```javascript
const num1 = 15;
const num2 = 4;

const sum = _____;         // 19
const difference = _____;  // 11
const product = _____;     // 60
const quotient = _____;    // 3.75
const remainder = _____;   // 3
```

### Exercise 2: Comparison Practice
What does each return? Guess first!

```javascript
console.log(10 > 5);       // ???
console.log("10" === 10);  // ???
console.log(0 === false);  // ???
console.log(null ?? "hi"); // ???
console.log(0 || "hi");    // ???
console.log(0 ?? "hi");    // ???
```

### Exercise 3: Can They Vote?
Determine if a person can vote:

```javascript
const age = 17;
const isCitizen = true;

const canVote = _____; // true only if age >= 18 AND citizen
console.log(`Can vote: ${canVote}`);
```

---

## 🎯 Challenge: Discount Calculator

Create a discount system:

```javascript
const originalPrice = 100;
const isMember = true;
const quantity = 3;

// Rules:
// - Members get 10% off
// - Buying 3+ items gets additional 5% off
// - Both discounts can stack

// Calculate the final price!
const memberDiscount = _____; 
const bulkDiscount = _____;
const finalPrice = _____;

console.log(`Final price: $${finalPrice}`);
// If member with 3 items: $100 * 0.9 * 0.95 = $85.50
```

---

## 🏆 Checkpoint

Before moving on, make sure you can:
- [ ] Use all arithmetic operators including `%` and `**`
- [ ] Explain why `===` is better than `==`
- [ ] Combine conditions with `&&`, `||`, and `!`
- [ ] Use the ternary operator
- [ ] Understand the difference between `||` and `??`

---

## 📚 What's Next?

Now you can work with data and perform operations. Time to make **decisions** in your code!

**Next up**: [Control Flow](./04-Control-Flow.md) - If statements, switches, and loops

Keep up the momentum! 🔥

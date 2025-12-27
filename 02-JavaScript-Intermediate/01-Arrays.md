# 📚 Arrays & Array Methods

> 💡 **Why This Matters**: Arrays are everywhere in programming! User lists, product catalogs, messages, search results - all are stored in arrays. Mastering array methods will make you 10x more productive.

---

## 🎯 Learning Objectives

By the end of this lesson, you will be able to:
- Create and manipulate arrays
- Use essential methods: `push`, `pop`, `shift`, `unshift`
- Transform data with `map`, `filter`, `reduce`
- Find elements with `find`, `findIndex`, `includes`
- Chain multiple methods together

---

## ⏱️ Estimated Time: 60 minutes

---

## 📦 What is an Array?

An array is an ordered list of values.

```javascript
// Empty array
const empty = [];

// Array of numbers
const numbers = [1, 2, 3, 4, 5];

// Array of strings
const fruits = ["🍎", "🍌", "🍇", "🍊"];

// Mixed types (possible but avoid when you can)
const mixed = [1, "hello", true, null];

// Array of objects (very common!)
const users = [
    { id: 1, name: "Alice" },
    { id: 2, name: "Bob" },
    { id: 3, name: "Charlie" }
];
```

---

## 🔍 Accessing Elements

Arrays are **zero-indexed** (first element is at index 0).

```javascript
const colors = ["red", "green", "blue", "yellow"];

console.log(colors[0]);    // "red" (first)
console.log(colors[2]);    // "blue" (third)
console.log(colors[colors.length - 1]);  // "yellow" (last)

// Modify an element
colors[1] = "lime";
console.log(colors);  // ["red", "lime", "blue", "yellow"]
```

---

## 📏 Array Properties

```javascript
const items = ["a", "b", "c"];

console.log(items.length);    // 3
console.log(Array.isArray(items));  // true
console.log(Array.isArray("hello")); // false
```

---

## ➕ Adding & Removing Elements

### End of Array

```javascript
const stack = ["a", "b"];

// Add to end
stack.push("c");
console.log(stack);  // ["a", "b", "c"]

stack.push("d", "e");  // Can add multiple!
console.log(stack);  // ["a", "b", "c", "d", "e"]

// Remove from end
const last = stack.pop();
console.log(last);   // "e"
console.log(stack);  // ["a", "b", "c", "d"]
```

### Beginning of Array

```javascript
const queue = ["b", "c"];

// Add to beginning
queue.unshift("a");
console.log(queue);  // ["a", "b", "c"]

// Remove from beginning
const first = queue.shift();
console.log(first);  // "a"
console.log(queue);  // ["b", "c"]
```

### 📊 Method Overview

| Method | Action | Returns |
|--------|--------|---------|
| `push(item)` | Add to end | New length |
| `pop()` | Remove from end | Removed item |
| `unshift(item)` | Add to start | New length |
| `shift()` | Remove from start | Removed item |

---

## ✨ The Big Three: Map, Filter, Reduce

These are the most important array methods. Master them!

### 🗺️ `map()` - Transform Each Element

Creates a new array by transforming every element.

```javascript
const numbers = [1, 2, 3, 4, 5];

// Double each number
const doubled = numbers.map(num => num * 2);
console.log(doubled);  // [2, 4, 6, 8, 10]

// Original array is unchanged!
console.log(numbers);  // [1, 2, 3, 4, 5]

// Real-world: Extract names from objects
const users = [
    { id: 1, name: "Alice", email: "alice@mail.com" },
    { id: 2, name: "Bob", email: "bob@mail.com" }
];

const names = users.map(user => user.name);
console.log(names);  // ["Alice", "Bob"]

// Create greeting messages
const greetings = names.map(name => `Hello, ${name}!`);
console.log(greetings);  // ["Hello, Alice!", "Hello, Bob!"]
```

---

### 🔍 `filter()` - Keep Only Matching Elements

Creates a new array with elements that pass a test.

```javascript
const numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];

// Keep only even numbers
const evens = numbers.filter(num => num % 2 === 0);
console.log(evens);  // [2, 4, 6, 8, 10]

// Keep numbers greater than 5
const big = numbers.filter(num => num > 5);
console.log(big);  // [6, 7, 8, 9, 10]

// Real-world: Filter active users
const users = [
    { name: "Alice", active: true },
    { name: "Bob", active: false },
    { name: "Charlie", active: true }
];

const activeUsers = users.filter(user => user.active);
console.log(activeUsers);
// [{ name: "Alice", active: true }, { name: "Charlie", active: true }]
```

---

### 📊 `reduce()` - Combine Into Single Value

Reduces an array to a single value (sum, object, string, etc.).

```javascript
const numbers = [1, 2, 3, 4, 5];

// Sum all numbers
const sum = numbers.reduce((total, num) => total + num, 0);
console.log(sum);  // 15

// How it works step by step:
// Step 1: total=0, num=1 → 0+1=1
// Step 2: total=1, num=2 → 1+2=3
// Step 3: total=3, num=3 → 3+3=6
// Step 4: total=6, num=4 → 6+4=10
// Step 5: total=10, num=5 → 10+5=15

// Find maximum
const max = numbers.reduce((biggest, num) => 
    num > biggest ? num : biggest
, numbers[0]);
console.log(max);  // 5

// Real-world: Calculate total price
const cart = [
    { name: "Shirt", price: 29.99, quantity: 2 },
    { name: "Pants", price: 49.99, quantity: 1 },
    { name: "Shoes", price: 89.99, quantity: 1 }
];

const total = cart.reduce((sum, item) => 
    sum + (item.price * item.quantity)
, 0);
console.log(`Total: $${total.toFixed(2)}`);  // "Total: $199.96"
```

---

## 🔗 Method Chaining

Combine methods for powerful data transformations!

```javascript
const products = [
    { name: "Laptop", price: 1000, inStock: true },
    { name: "Phone", price: 500, inStock: true },
    { name: "Tablet", price: 300, inStock: false },
    { name: "Watch", price: 200, inStock: true }
];

// Get names of affordable in-stock items (under $600)
const affordableItems = products
    .filter(p => p.inStock)              // Keep in-stock
    .filter(p => p.price < 600)          // Keep under $600
    .map(p => p.name);                   // Get just names

console.log(affordableItems);  // ["Phone", "Watch"]

// Calculate total value of in-stock items
const totalValue = products
    .filter(p => p.inStock)
    .reduce((sum, p) => sum + p.price, 0);

console.log(`In-stock value: $${totalValue}`);  // "$1700"
```

---

## 🔎 Finding Elements

### `find()` - Get First Match

```javascript
const users = [
    { id: 1, name: "Alice" },
    { id: 2, name: "Bob" },
    { id: 3, name: "Charlie" }
];

const user = users.find(u => u.id === 2);
console.log(user);  // { id: 2, name: "Bob" }

const notFound = users.find(u => u.id === 999);
console.log(notFound);  // undefined
```

### `findIndex()` - Get Index of First Match

```javascript
const index = users.findIndex(u => u.name === "Charlie");
console.log(index);  // 2

const notFoundIndex = users.findIndex(u => u.name === "Diana");
console.log(notFoundIndex);  // -1
```

### `includes()` - Check if Value Exists

```javascript
const fruits = ["apple", "banana", "orange"];

console.log(fruits.includes("banana"));  // true
console.log(fruits.includes("grape"));   // false
```

### `some()` & `every()` - Test Conditions

```javascript
const numbers = [1, 2, 3, 4, 5];

// Does ANY element pass the test?
console.log(numbers.some(n => n > 3));   // true
console.log(numbers.some(n => n > 10));  // false

// Do ALL elements pass the test?
console.log(numbers.every(n => n > 0));  // true
console.log(numbers.every(n => n > 3));  // false
```

---

## ✂️ More Useful Methods

### `slice()` - Extract a Portion (Non-Destructive)

```javascript
const letters = ["a", "b", "c", "d", "e"];

console.log(letters.slice(1, 4));   // ["b", "c", "d"]
console.log(letters.slice(2));      // ["c", "d", "e"]
console.log(letters.slice(-2));     // ["d", "e"] (last 2)

// Original unchanged!
console.log(letters);  // ["a", "b", "c", "d", "e"]
```

### `splice()` - Add/Remove Elements (Destructive!)

```javascript
const colors = ["red", "green", "blue"];

// Remove 1 element at index 1
const removed = colors.splice(1, 1);
console.log(removed);  // ["green"]
console.log(colors);   // ["red", "blue"]

// Insert at index 1
colors.splice(1, 0, "yellow", "purple");
console.log(colors);   // ["red", "yellow", "purple", "blue"]

// Replace: remove 1 and insert 2
colors.splice(0, 1, "pink", "orange");
console.log(colors);   // ["pink", "orange", "yellow", "purple", "blue"]
```

### `concat()` & Spread - Combine Arrays

```javascript
const arr1 = [1, 2];
const arr2 = [3, 4];

// concat method
const combined1 = arr1.concat(arr2);
console.log(combined1);  // [1, 2, 3, 4]

// Spread operator (modern, preferred!)
const combined2 = [...arr1, ...arr2];
console.log(combined2);  // [1, 2, 3, 4]

// Add elements while spreading
const combined3 = [...arr1, 2.5, ...arr2, 5];
console.log(combined3);  // [1, 2, 2.5, 3, 4, 5]
```

---

## 🔄 Sorting & Reversing

```javascript
// Reverse (mutates original!)
const nums = [1, 2, 3];
nums.reverse();
console.log(nums);  // [3, 2, 1]

// Sort strings (alphabetically)
const fruits = ["banana", "apple", "cherry"];
fruits.sort();
console.log(fruits);  // ["apple", "banana", "cherry"]

// Sort numbers (need compare function!)
const numbers = [10, 2, 30, 21];
numbers.sort();  // ❌ Wrong! Sorts as strings: [10, 2, 21, 30]

numbers.sort((a, b) => a - b);  // ✅ Ascending
console.log(numbers);  // [2, 10, 21, 30]

numbers.sort((a, b) => b - a);  // ✅ Descending
console.log(numbers);  // [30, 21, 10, 2]
```

---

## 🎨 Destructuring Arrays

Extract values into variables.

```javascript
const rgb = [255, 128, 64];

// Without destructuring
const red = rgb[0];
const green = rgb[1];
const blue = rgb[2];

// With destructuring ✨
const [r, g, b] = rgb;
console.log(r, g, b);  // 255 128 64

// Skip elements
const [first, , third] = rgb;
console.log(first, third);  // 255 64

// Rest pattern
const [head, ...tail] = [1, 2, 3, 4, 5];
console.log(head);  // 1
console.log(tail);  // [2, 3, 4, 5]

// Swap variables!
let a = 1, b = 2;
[a, b] = [b, a];
console.log(a, b);  // 2, 1
```

---

## 💡 Pro Tips

1. **Don't mutate** when you can avoid it - use `map`, `filter`, `slice`
2. **Chain methods** for clean, readable code
3. **Use `find`** instead of `filter()[0]`
4. **Remember**: `sort()` mutates and sorts as strings by default!
5. **Spread operator** is your friend for copies

---

## ⚠️ Common Mistakes

### ❌ Forgetting `return` in arrow functions with braces
```javascript
// Wrong - returns undefined!
const doubled = numbers.map(n => { n * 2 });

// Correct
const doubled = numbers.map(n => n * 2);
const doubled = numbers.map(n => { return n * 2; });
```

### ❌ Mutating when you shouldn't
```javascript
// Dangerous!
const original = [1, 2, 3];
const modified = original;
modified.push(4);
console.log(original);  // [1, 2, 3, 4] 😱

// Safe copy
const modified = [...original];
modified.push(4);
console.log(original);  // [1, 2, 3] ✅
```

---

## ✅ Try It Yourself

### Exercise 1: Double the Evens
Filter even numbers, then double them:

```javascript
const numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];

const result = _____; // Should be [4, 8, 12, 16, 20]
```

### Exercise 2: Find the User
Find the user with email "bob@mail.com":

```javascript
const users = [
    { name: "Alice", email: "alice@mail.com" },
    { name: "Bob", email: "bob@mail.com" },
    { name: "Charlie", email: "charlie@mail.com" }
];

const bob = _____; // { name: "Bob", email: "bob@mail.com" }
```

### Exercise 3: Group by Category
Count how many products are in each category:

```javascript
const products = [
    { name: "Shirt", category: "Clothing" },
    { name: "Laptop", category: "Electronics" },
    { name: "Pants", category: "Clothing" },
    { name: "Phone", category: "Electronics" },
    { name: "Hat", category: "Clothing" }
];

// Result should be: { Clothing: 3, Electronics: 2 }
const counts = products.reduce((acc, product) => {
    // Your code here
}, {});
```

---

## 🧪 Mini-Project: Student Grade Analyzer

```javascript
const students = [
    { name: "Alice", score: 92 },
    { name: "Bob", score: 78 },
    { name: "Charlie", score: 85 },
    { name: "Diana", score: 68 },
    { name: "Eve", score: 95 }
];

// 1. Get names of students who passed (score >= 70)
const passingStudents = students
    .filter(s => _____)
    .map(s => _____);

// 2. Calculate class average
const average = students.reduce((sum, s) => _____, 0) / students.length;

// 3. Find highest scorer
const topStudent = students.reduce((top, s) => 
    _____ ? s : top
);

// 4. Create grade report
const gradeReport = students.map(s => ({
    name: s.name,
    score: s.score,
    grade: s.score >= 90 ? "A" : s.score >= 80 ? "B" : s.score >= 70 ? "C" : "F",
    passed: s.score >= 70
}));

console.log("Passing:", passingStudents);
console.log("Average:", average.toFixed(2));
console.log("Top Student:", topStudent.name);
console.log("Report:", gradeReport);
```

---

## 🏆 Checkpoint

Before moving on, make sure you can:
- [ ] Use `push`, `pop`, `shift`, `unshift`
- [ ] Transform arrays with `map`
- [ ] Filter arrays with `filter`
- [ ] Aggregate data with `reduce`
- [ ] Find elements with `find` and `findIndex`
- [ ] Chain multiple array methods

---

## 📚 What's Next?

Arrays mastered! Now let's learn about **Objects** - the other fundamental data structure.

**Next up**: [Objects](./02-Objects.md)

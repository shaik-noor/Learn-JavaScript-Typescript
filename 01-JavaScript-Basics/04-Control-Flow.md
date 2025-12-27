# 🔀 Control Flow

> 💡 **Why This Matters**: Programs need to make decisions and repeat actions. Control flow is how you tell JavaScript "do this IF that" or "keep doing this UNTIL...".

---

## 🎯 Learning Objectives

By the end of this lesson, you will be able to:
- Write conditional statements with `if`, `else if`, and `else`
- Use `switch` for multiple conditions
- Create loops with `for`, `while`, and `do...while`
- Iterate over arrays with `for...of`
- Control loop flow with `break` and `continue`

---

## ⏱️ Estimated Time: 45 minutes

---

## 🌳 Conditional Statements

Make decisions based on conditions.

```
        ┌─────────────┐
        │  Condition  │
        └──────┬──────┘
               │
        ┌──────┴──────┐
        ▼             ▼
    [TRUE]        [FALSE]
       │              │
   Do this        Do that
```

---

### `if` Statement

Execute code only when a condition is true.

```javascript
const temperature = 35;

if (temperature > 30) {
    console.log("🔥 It's hot outside!");
}
// Output: "🔥 It's hot outside!"
```

### `if...else`

Do one thing or another.

```javascript
const age = 16;

if (age >= 18) {
    console.log("✅ You can vote!");
} else {
    console.log("❌ Too young to vote.");
}
// Output: "❌ Too young to vote."
```

### `if...else if...else`

Multiple conditions.

```javascript
const score = 75;

if (score >= 90) {
    console.log("Grade: A 🌟");
} else if (score >= 80) {
    console.log("Grade: B 👍");
} else if (score >= 70) {
    console.log("Grade: C 👌");
} else if (score >= 60) {
    console.log("Grade: D 😐");
} else {
    console.log("Grade: F 📚");
}
// Output: "Grade: C 👌"
```

### 💡 Real-World Example: Time-Based Greeting

```javascript
const hour = new Date().getHours();  // Gets current hour (0-23)

if (hour < 12) {
    console.log("Good morning! ☀️");
} else if (hour < 17) {
    console.log("Good afternoon! 🌤️");
} else if (hour < 21) {
    console.log("Good evening! 🌆");
} else {
    console.log("Good night! 🌙");
}
```

---

## 🔀 Switch Statement

Best for comparing a single value against multiple options.

```javascript
const day = "Wednesday";

switch (day) {
    case "Monday":
        console.log("Start of the work week 💼");
        break;
    case "Tuesday":
    case "Wednesday":
    case "Thursday":
        console.log("Midweek grind 💪");
        break;
    case "Friday":
        console.log("TGIF! 🎉");
        break;
    case "Saturday":
    case "Sunday":
        console.log("Weekend vibes 🎊");
        break;
    default:
        console.log("Invalid day");
}
// Output: "Midweek grind 💪"
```

> ⚠️ **Important**: Don't forget `break`! Without it, code "falls through" to the next case.

### Switch vs If-Else: When to Use Which?

| Use `switch` when... | Use `if-else` when... |
|---------------------|----------------------|
| Comparing one value to many options | Using complex conditions |
| Values are discrete (exact matches) | Comparing ranges (`>`, `<`) |
| Multiple cases share the same code | Conditions are unrelated |

---

## 🔄 Loops

Repeat actions multiple times.

### `for` Loop

When you know how many times to repeat.

```javascript
// Count from 1 to 5
for (let i = 1; i <= 5; i++) {
    console.log(`Count: ${i}`);
}
// Output: Count: 1, Count: 2, Count: 3, Count: 4, Count: 5

// Breaking down the syntax:
// for (initialization; condition; update) {
//     code to repeat
// }
```

### Common `for` Loop Patterns

```javascript
// Counting up
for (let i = 0; i < 5; i++) {
    console.log(i);  // 0, 1, 2, 3, 4
}

// Counting down
for (let i = 5; i > 0; i--) {
    console.log(i);  // 5, 4, 3, 2, 1
}

// Counting by 2s
for (let i = 0; i <= 10; i += 2) {
    console.log(i);  // 0, 2, 4, 6, 8, 10
}

// Loop through an array
const colors = ["red", "green", "blue"];
for (let i = 0; i < colors.length; i++) {
    console.log(colors[i]);
}
```

---

### `for...of` Loop (Modern - Preferred! ✨)

Easiest way to loop through arrays and strings.

```javascript
const fruits = ["🍎", "🍌", "🍇"];

// Simple and clean!
for (const fruit of fruits) {
    console.log(fruit);
}
// Output: 🍎, 🍌, 🍇

// Loop through a string
const word = "Hello";
for (const letter of word) {
    console.log(letter);
}
// Output: H, e, l, l, o
```

---

### `for...in` Loop

Loop through object keys.

```javascript
const person = {
    name: "Alice",
    age: 25,
    city: "NYC"
};

for (const key in person) {
    console.log(`${key}: ${person[key]}`);
}
// Output:
// name: Alice
// age: 25
// city: NYC
```

> ⚠️ Use `for...of` for arrays, `for...in` for objects.

---

### `while` Loop

Repeat while a condition is true.

```javascript
let count = 0;

while (count < 3) {
    console.log(`Count is: ${count}`);
    count++;
}
// Output: Count is: 0, Count is: 1, Count is: 2

// Real-world: Wait for user input (conceptual)
let userInput = "";
while (userInput !== "exit") {
    // Process input...
    // userInput = getInput();  // Simulated
    break;  // Adding break to prevent infinite loop in this example
}
```

### `do...while` Loop

Always runs at least once, then checks condition.

```javascript
let number = 10;

do {
    console.log(`Number is: ${number}`);
    number++;
} while (number < 5);

// Output: "Number is: 10"
// (Runs once even though 10 is not < 5!)
```

### When to Use Which Loop?

| Loop Type | Use When... |
|-----------|------------|
| `for` | You know exactly how many iterations |
| `for...of` | Looping through arrays or strings |
| `for...in` | Looping through object keys |
| `while` | You don't know when to stop (check first) |
| `do...while` | Must run at least once (check after) |

---

## 🛑 Loop Control

### `break` - Exit the Loop Immediately

```javascript
// Find the first even number
const numbers = [1, 3, 5, 4, 7, 9];

for (const num of numbers) {
    if (num % 2 === 0) {
        console.log(`Found even number: ${num}`);
        break;  // Stop looking!
    }
}
// Output: "Found even number: 4"
```

### `continue` - Skip to Next Iteration

```javascript
// Print only odd numbers
for (let i = 1; i <= 10; i++) {
    if (i % 2 === 0) {
        continue;  // Skip even numbers
    }
    console.log(i);
}
// Output: 1, 3, 5, 7, 9
```

---

## 🎨 Nested Loops

Loops inside loops.

```javascript
// Create a multiplication table
for (let i = 1; i <= 3; i++) {
    for (let j = 1; j <= 3; j++) {
        console.log(`${i} x ${j} = ${i * j}`);
    }
    console.log("---");
}
// Output:
// 1 x 1 = 1
// 1 x 2 = 2
// 1 x 3 = 3
// ---
// 2 x 1 = 2
// ... etc
```

### 💡 Real-World: Grid Pattern

```javascript
// Print a 3x3 grid
let grid = "";
for (let row = 0; row < 3; row++) {
    for (let col = 0; col < 3; col++) {
        grid += "⬜ ";
    }
    grid += "\n";
}
console.log(grid);
// Output:
// ⬜ ⬜ ⬜
// ⬜ ⬜ ⬜
// ⬜ ⬜ ⬜
```

---

## 💡 Pro Tips

1. **Avoid infinite loops** - Always ensure your loop condition will eventually be false
2. **Use `for...of`** for arrays - Cleaner than traditional `for`
3. **Keep loops simple** - If it's getting complex, extract to a function
4. **Use `break` early** - Don't loop more than necessary

---

## ⚠️ Common Mistakes to Avoid

### ❌ Mistake 1: Infinite Loop
```javascript
// This never ends!
let i = 0;
while (i < 5) {
    console.log(i);
    // Forgot i++!
}
```

### ❌ Mistake 2: Off-by-One Error
```javascript
const arr = [1, 2, 3];

// Wrong - goes past the end!
for (let i = 0; i <= arr.length; i++) { }

// Correct
for (let i = 0; i < arr.length; i++) { }
```

### ❌ Mistake 3: Missing Break in Switch
```javascript
// Falls through to default!
switch (value) {
    case 1:
        console.log("One");
    // Missing break!
    default:
        console.log("Default");
}
```

---

## ✅ Try It Yourself

### Exercise 1: FizzBuzz (Classic!)
Print numbers 1-20, but:
- Print "Fizz" for multiples of 3
- Print "Buzz" for multiples of 5
- Print "FizzBuzz" for multiples of both

```javascript
for (let i = 1; i <= 20; i++) {
    // Your code here
}
```

### Exercise 2: Sum of Numbers
Calculate the sum of numbers from 1 to 100:

```javascript
let sum = 0;
// Your loop here

console.log(`Sum: ${sum}`);  // Should be 5050
```

### Exercise 3: Find the Index
Find the index of "banana" in the array:

```javascript
const fruits = ["apple", "orange", "banana", "grape"];
let bananaIndex = -1;

// Your code here

console.log(`Banana is at index: ${bananaIndex}`);  // Should be 2
```

---

## 🧪 Mini-Project: Grade Calculator

Build a grade calculator that:
1. Takes an array of scores
2. Calculates the average
3. Determines the letter grade
4. Identifies the highest and lowest scores

```javascript
const scores = [85, 92, 78, 65, 88, 95, 73];

// Calculate average
let total = 0;
for (const score of scores) {
    // Add to total
}
const average = total / scores.length;

// Find highest and lowest
let highest = scores[0];
let lowest = scores[0];
for (const score of scores) {
    // Update highest and lowest
}

// Determine letter grade (using if/else or switch)
let grade;
// Your code here

console.log(`
📊 Grade Report
---------------
Scores: ${scores.join(", ")}
Average: ${average.toFixed(2)}
Highest: ${highest}
Lowest: ${lowest}
Grade: ${grade}
`);
```

---

## 🎯 Challenge: Number Guessing Game Logic

Create the logic for a number guessing game:

```javascript
const secretNumber = 7;  // In a real game, this would be random
const guesses = [3, 8, 5, 7];  // Simulated user guesses

for (const guess of guesses) {
    if (guess === secretNumber) {
        console.log(`🎉 Correct! The number was ${secretNumber}!`);
        // Stop the game
    } else if (guess < secretNumber) {
        console.log(`📈 ${guess} is too low!`);
    } else {
        console.log(`📉 ${guess} is too high!`);
    }
}
```

---

## 🏆 Checkpoint

Before moving on, make sure you can:
- [ ] Write `if/else if/else` statements
- [ ] Use `switch` for multiple cases
- [ ] Create `for`, `while`, and `do...while` loops
- [ ] Use `for...of` to iterate arrays
- [ ] Use `break` and `continue` appropriately

---

## 📚 What's Next?

You can store data, manipulate it, and control program flow. Now let's make your code **reusable**!

**Next up**: [Functions](./05-Functions-Basics.md) - The building blocks of modular code

Almost done with the basics! 🎯

# ✨ Modern JavaScript Features (ES6+)

> 💡 **Why This Matters**: Modern JavaScript (ES6 and beyond) introduced features that make code cleaner, more readable, and more powerful. These are used everywhere in professional codebases!

---

## 🎯 Learning Objectives

By the end of this lesson, you will be able to:
- Use template literals for dynamic strings
- Apply destructuring for arrays and objects
- Leverage spread and rest operators
- Use default and rest parameters in functions
- Work with optional chaining and nullish coalescing
- Understand shorthand object syntax

---

## ⏱️ Estimated Time: 45 minutes

---

## 🔤 Template Literals

Better strings with backticks!

```javascript
const name = "Alice";
const age = 25;

// ❌ Old way: String concatenation
const message1 = "Hello, " + name + "! You are " + age + " years old.";

// ✅ Modern way: Template literals
const message2 = `Hello, ${name}! You are ${age} years old.`;

console.log(message2);  // "Hello, Alice! You are 25 years old."
```

### Expressions Inside `${}`

```javascript
const price = 19.99;
const quantity = 3;

// Math expressions
console.log(`Total: $${price * quantity}`);  // "Total: $59.97"

// Function calls
console.log(`Uppercase: ${name.toUpperCase()}`);  // "Uppercase: ALICE"

// Ternary operators
console.log(`Status: ${age >= 18 ? 'Adult' : 'Minor'}`);  // "Status: Adult"
```

### Multi-line Strings

```javascript
// ❌ Old way: Ugly escaped newlines
const html1 = "<div>\n  <h1>Title</h1>\n  <p>Content</p>\n</div>";

// ✅ Modern way: Natural multi-line
const html2 = `
<div>
  <h1>Title</h1>
  <p>Content</p>
</div>
`;
```

### Tagged Templates (Advanced)

```javascript
function highlight(strings, ...values) {
    return strings.reduce((result, str, i) => {
        return result + str + (values[i] ? `<mark>${values[i]}</mark>` : '');
    }, '');
}

const keyword = "JavaScript";
const result = highlight`Learn ${keyword} today!`;
console.log(result);  // "Learn <mark>JavaScript</mark> today!"
```

---

## 📦 Destructuring

Extract values from arrays and objects into variables.

### Array Destructuring

```javascript
const colors = ["red", "green", "blue"];

// ❌ Old way
const first = colors[0];
const second = colors[1];

// ✅ Modern way
const [primary, secondary, tertiary] = colors;
console.log(primary);   // "red"
console.log(secondary); // "green"

// Skip elements
const [first, , third] = colors;
console.log(first, third);  // "red" "blue"

// Default values
const [a, b, c, d = "yellow"] = colors;
console.log(d);  // "yellow"

// Rest pattern (get the remaining items)
const [head, ...tail] = [1, 2, 3, 4, 5];
console.log(head);  // 1
console.log(tail);  // [2, 3, 4, 5]

// Swap variables!
let x = 1, y = 2;
[x, y] = [y, x];
console.log(x, y);  // 2 1
```

### Object Destructuring

```javascript
const person = {
    name: "Bob",
    age: 30,
    city: "NYC",
    country: "USA"
};

// ❌ Old way
const name = person.name;
const age = person.age;

// ✅ Modern way
const { name, age, city } = person;
console.log(name, age, city);  // "Bob" 30 "NYC"

// Rename variables
const { name: userName, age: userAge } = person;
console.log(userName);  // "Bob"

// Default values
const { name, job = "Unknown" } = person;
console.log(job);  // "Unknown"

// Nested destructuring
const user = {
    id: 1,
    profile: {
        email: "bob@mail.com",
        avatar: "avatar.jpg"
    }
};

const { profile: { email, avatar } } = user;
console.log(email);  // "bob@mail.com"
```

### Function Parameter Destructuring

```javascript
// ❌ Old way
function greet(user) {
    console.log(`Hello, ${user.name}!`);
}

// ✅ Modern way - Destructure in parameters
function greet({ name, age = 0 }) {
    console.log(`Hello, ${name}! Age: ${age}`);
}

greet({ name: "Alice", age: 25 });  // "Hello, Alice! Age: 25"
greet({ name: "Bob" });              // "Hello, Bob! Age: 0"

// Great for options objects!
function createUser({ name, email, role = 'user', active = true }) {
    return { name, email, role, active, createdAt: new Date() };
}

const newUser = createUser({
    email: "alice@mail.com",
    name: "Alice"
    // role and active use defaults
});
```

---

## 🌊 Spread Operator (`...`)

Expands arrays/objects into individual elements.

### Spread with Arrays

```javascript
const arr1 = [1, 2, 3];
const arr2 = [4, 5, 6];

// Combine arrays
const combined = [...arr1, ...arr2];
console.log(combined);  // [1, 2, 3, 4, 5, 6]

// Add elements while spreading
const withMore = [0, ...arr1, 3.5, ...arr2, 7];
console.log(withMore);  // [0, 1, 2, 3, 3.5, 4, 5, 6, 7]

// Copy an array (shallow)
const copy = [...arr1];
copy.push(4);
console.log(arr1);  // [1, 2, 3] (unchanged!)
console.log(copy);  // [1, 2, 3, 4]

// Convert string to array
const letters = [..."Hello"];
console.log(letters);  // ["H", "e", "l", "l", "o"]

// Use with Math functions
const numbers = [5, 2, 8, 1, 9];
console.log(Math.max(...numbers));  // 9
console.log(Math.min(...numbers));  // 1
```

### Spread with Objects

```javascript
const defaults = {
    theme: "light",
    language: "en",
    notifications: true
};

const userPrefs = {
    theme: "dark"
};

// Merge objects (later values override earlier)
const settings = { ...defaults, ...userPrefs };
console.log(settings);
// { theme: "dark", language: "en", notifications: true }

// Clone with modifications
const user = { name: "Alice", age: 25 };
const updated = { ...user, age: 26, city: "NYC" };
console.log(updated);  // { name: "Alice", age: 26, city: "NYC" }
```

---

## 📥 Rest Parameters (`...`)

Collects multiple items into an array (opposite of spread).

```javascript
// Collect remaining arguments
function sum(...numbers) {
    return numbers.reduce((total, n) => total + n, 0);
}

console.log(sum(1, 2));           // 3
console.log(sum(1, 2, 3, 4, 5));  // 15

// Mix with regular parameters
function introduce(greeting, ...names) {
    console.log(`${greeting} ${names.join(' and ')}!`);
}

introduce("Hello", "Alice", "Bob", "Charlie");
// "Hello Alice and Bob and Charlie!"

// In destructuring
const [first, second, ...rest] = [1, 2, 3, 4, 5];
console.log(rest);  // [3, 4, 5]

const { name, ...otherProps } = { name: "Alice", age: 25, city: "NYC" };
console.log(otherProps);  // { age: 25, city: "NYC" }
```

---

## ⚡ Default Parameters

Provide default values when arguments aren't passed.

```javascript
// ❌ Old way
function greet(name) {
    name = name || "Guest";
    console.log("Hello, " + name);
}

// ✅ Modern way
function greet(name = "Guest") {
    console.log(`Hello, ${name}!`);
}

greet("Alice");  // "Hello, Alice!"
greet();         // "Hello, Guest!"

// With expressions
function createId(prefix = "id", timestamp = Date.now()) {
    return `${prefix}_${timestamp}`;
}

console.log(createId());                // "id_1703692800000"
console.log(createId("user"));          // "user_1703692800000"

// Defaults can reference other parameters!
function createUser(name, role = "user", id = `${role}_${Date.now()}`) {
    return { name, role, id };
}
```

---

## ❓ Optional Chaining (`?.`)

Safely access nested properties that might not exist.

```javascript
const user = {
    name: "Alice",
    address: {
        city: "NYC"
    }
};

// ❌ Old way: Lots of checking
const city = user && user.address && user.address.city;

// ✅ Modern way: Optional chaining
const city = user?.address?.city;
console.log(city);  // "NYC"

// Works with undefined/null
const country = user?.address?.country;
console.log(country);  // undefined (no error!)

const noUser = null;
console.log(noUser?.name);  // undefined (not an error!)

// With arrays
const users = [{ name: "Alice" }, { name: "Bob" }];
console.log(users?.[0]?.name);  // "Alice"
console.log(users?.[5]?.name);  // undefined

// With function calls
const result = user.getName?.();  // Only calls if getName exists
```

---

## ?? Nullish Coalescing (`??`)

Use default only for `null` or `undefined`, not other falsy values.

```javascript
// ❌ Problem with || operator
const score = 0;
console.log(score || 100);  // 100 (wrong! 0 is a valid score)

// ✅ Solution: ??
console.log(score ?? 100);  // 0 (correct!)

// Only null and undefined trigger the default
console.log(null ?? "default");       // "default"
console.log(undefined ?? "default");  // "default"
console.log(0 ?? "default");          // 0
console.log("" ?? "default");         // ""
console.log(false ?? "default");      // false

// Combined with optional chaining
const user = { settings: { volume: 0 } };
const volume = user?.settings?.volume ?? 50;
console.log(volume);  // 0 (not 50!)
```

---

## 📝 Shorthand Object Syntax

When variable name matches property name:

```javascript
const name = "Alice";
const age = 25;
const city = "NYC";

// ❌ Old way
const user1 = { name: name, age: age, city: city };

// ✅ Shorthand
const user2 = { name, age, city };
console.log(user2);  // { name: "Alice", age: 25, city: "NYC" }

// Mixed
const status = "active";
const user3 = { 
    name,          // Shorthand
    age,           // Shorthand
    city: "LA",    // Different value
    status         // Shorthand
};

// Shorthand methods
const calculator = {
    value: 0,
    
    // ❌ Old way
    add: function(n) { this.value += n; },
    
    // ✅ Shorthand
    subtract(n) { this.value -= n; },
    multiply(n) { this.value *= n; }
};
```

---

## 🔄 Computed Property Names

Dynamic property names in object literals:

```javascript
const key = "dynamicKey";

// ❌ Old way
const obj1 = {};
obj1[key] = "value";

// ✅ Modern way
const obj2 = {
    [key]: "value",
    [`${key}2`]: "value2"
};

console.log(obj2);  // { dynamicKey: "value", dynamicKey2: "value2" }

// Practical example: State management
function setState(key, value) {
    return {
        [key]: value,
        lastUpdated: new Date()
    };
}

const update = setState("username", "alice");
console.log(update);  // { username: "alice", lastUpdated: Date }
```

---

## 💡 Pro Tips

1. **Use template literals** for any string with variables
2. **Destructure** in function parameters for cleaner APIs
3. **Prefer `??`** over `||` for defaults when `0`, `""`, or `false` are valid
4. **Chain `?.`** when accessing uncertain nested properties
5. **Use spread** to avoid mutating original arrays/objects

---

## ✅ Try It Yourself

### Exercise 1: Refactor with Destructuring

```javascript
// Refactor this function to use destructuring
function displayUser(user) {
    const name = user.name;
    const email = user.email;
    const age = user.age || 0;
    
    console.log(`${name} (${email}) - Age: ${age}`);
}

// Your version with destructuring:
function displayUser({ _____ }) {
    console.log(`${name} (${email}) - Age: ${age}`);
}
```

### Exercise 2: Safe Property Access

```javascript
const data = {
    user: {
        profile: {
            name: "Alice"
        }
    }
};

// Safely access these (might not exist):
const userName = _____;    // "Alice"
const userAge = _____;     // undefined
const userCity = _____;    // "Unknown" (default)
```

### Exercise 3: Merge with Spread

```javascript
const product = { name: "Widget", price: 10 };
const update = { price: 15, stock: 100 };

// Create merged object with spread
const updatedProduct = _____; // { name: "Widget", price: 15, stock: 100 }
```

---

## 🧪 Mini-Project: Config Builder

Create a configuration builder that uses modern features:

```javascript
// Config builder with defaults and merging
function createConfig({
    theme = "light",
    language = "en",
    fontSize = 16,
    features = {}
} = {}) {
    const defaults = {
        animations: true,
        darkMode: false,
        notifications: true
    };
    
    return {
        theme,
        language,
        fontSize,
        features: { ...defaults, ...features },
        createdAt: new Date().toISOString()
    };
}

// Usage
const config1 = createConfig();
console.log(config1);
/*
{
    theme: "light",
    language: "en", 
    fontSize: 16,
    features: { animations: true, darkMode: false, notifications: true },
    createdAt: "2024-01-01T..."
}
*/

const config2 = createConfig({
    theme: "dark",
    features: { darkMode: true }
});
console.log(config2);
/*
{
    theme: "dark",
    language: "en",
    fontSize: 16,
    features: { animations: true, darkMode: true, notifications: true },
    createdAt: "2024-01-01T..."
}
*/
```

---

## 🏆 Checkpoint

Before moving on, make sure you can:
- [ ] Use template literals with expressions
- [ ] Destructure arrays and objects
- [ ] Apply spread operator for copies and merging
- [ ] Use rest parameters to collect arguments
- [ ] Apply default parameters in functions
- [ ] Use `?.` for safe property access
- [ ] Use `??` for null/undefined defaults

---

## 🎉 Module Complete!

Congratulations! You've completed JavaScript Intermediate! 🎊

You now understand:
- ✅ Arrays and powerful array methods
- ✅ Objects and the `this` keyword
- ✅ DOM manipulation and events
- ✅ Modern JavaScript features

---

## 📚 What's Next?

Ready for the advanced stuff? Let's dive deep!

**Next up**: [Asynchronous JavaScript](../03-JavaScript-Advanced/01-Async-Programming.md)

You're making excellent progress! 🚀

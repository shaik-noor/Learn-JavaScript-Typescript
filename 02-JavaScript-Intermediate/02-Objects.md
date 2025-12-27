# 🗃️ Objects

> 💡 **Why This Matters**: Objects are how we model real-world entities in code. A user, a product, a blog post - they're all objects with properties and behaviors.

---

## 🎯 Learning Objectives

By the end of this lesson, you will be able to:
- Create objects with properties and methods
- Access and modify object properties
- Understand the `this` keyword
- Use destructuring to extract values
- Apply object methods like `Object.keys()`, `Object.values()`, `Object.entries()`

---

## ⏱️ Estimated Time: 45 minutes

---

## 📦 What is an Object?

An object is a collection of **key-value pairs** (properties) that represent a real thing.

```javascript
// A real-world entity as an object
const user = {
    firstName: "Alice",      // Property: string
    lastName: "Johnson",
    age: 28,                 // Property: number
    isAdmin: false,          // Property: boolean
    hobbies: ["coding", "reading"],  // Property: array
    address: {               // Property: nested object
        city: "New York",
        zip: "10001"
    }
};

console.log(user);
```

**Think of it as**: A labeled container with compartments, each holding different types of information.

```
┌──────────────────────────────────────┐
│               USER                   │
├──────────────┬───────────────────────┤
│ firstName    │ "Alice"               │
│ lastName     │ "Johnson"             │
│ age          │ 28                    │
│ isAdmin      │ false                 │
│ hobbies      │ ["coding", "reading"] │
└──────────────┴───────────────────────┘
```

---

## 🔍 Accessing Properties

Two ways to access object properties:

### Dot Notation (Preferred)

```javascript
console.log(user.firstName);      // "Alice"
console.log(user.age);            // 28
console.log(user.address.city);   // "New York"
```

### Bracket Notation (For Dynamic Keys)

```javascript
console.log(user["firstName"]);   // "Alice"

// Essential for dynamic property names
const key = "lastName";
console.log(user[key]);           // "Johnson"

// Required for keys with special characters or spaces
const product = {
    "product-name": "Widget",
    "price in USD": 29.99
};
console.log(product["product-name"]);  // "Widget"
```

---

## ✏️ Modifying Objects

```javascript
const car = {
    brand: "Toyota",
    year: 2020
};

// Update existing property
car.year = 2021;

// Add new property
car.color = "blue";
car.isElectric = false;

// Delete property
delete car.isElectric;

console.log(car);  // { brand: "Toyota", year: 2021, color: "blue" }
```

---

## 🎭 Methods: Functions Inside Objects

When a function is a property of an object, it's called a **method**.

```javascript
const calculator = {
    value: 0,
    
    add(number) {
        this.value += number;
        return this;  // Enables chaining!
    },
    
    subtract(number) {
        this.value -= number;
        return this;
    },
    
    getResult() {
        return this.value;
    },
    
    reset() {
        this.value = 0;
        return this;
    }
};

// Method chaining!
calculator.add(10).subtract(3).add(5);
console.log(calculator.getResult());  // 12
```

---

## 🎯 The `this` Keyword

`this` refers to the object that is executing the current function.

```javascript
const person = {
    name: "Alice",
    age: 25,
    
    introduce() {
        console.log(`Hi, I'm ${this.name} and I'm ${this.age} years old.`);
    },
    
    haveBirthday() {
        this.age++;
        console.log(`Happy birthday! Now I'm ${this.age}.`);
    }
};

person.introduce();     // "Hi, I'm Alice and I'm 25 years old."
person.haveBirthday();  // "Happy birthday! Now I'm 26."
```

### ⚠️ Arrow Functions and `this`

Arrow functions do NOT have their own `this` - they inherit it from the surrounding scope.

```javascript
const person = {
    name: "Bob",
    
    // Regular function - `this` works correctly
    greetRegular() {
        console.log(`Hello, ${this.name}`);
    },
    
    // Arrow function - `this` is NOT the object!
    greetArrow: () => {
        console.log(`Hello, ${this.name}`);  // `this` is undefined or window
    }
};

person.greetRegular();  // "Hello, Bob" ✅
person.greetArrow();    // "Hello, undefined" ❌
```

> 💡 **Rule**: Use regular functions for object methods, arrow functions for callbacks.

---

## 🎨 Object Destructuring

Extract properties into variables - clean and concise!

```javascript
const user = {
    name: "Charlie",
    email: "charlie@mail.com",
    age: 30,
    location: "NYC"
};

// Without destructuring 😐
const name = user.name;
const email = user.email;

// With destructuring ✨
const { name, email, age } = user;
console.log(name, email, age);  // "Charlie" "charlie@mail.com" 30

// Rename while destructuring
const { name: userName, email: userEmail } = user;
console.log(userName);  // "Charlie"

// Default values
const { name, country = "USA" } = user;
console.log(country);  // "USA" (default used since not in object)

// Nested destructuring
const company = {
    name: "TechCorp",
    address: {
        city: "Boston",
        zip: "02101"
    }
};

const { address: { city, zip } } = company;
console.log(city, zip);  // "Boston" "02101"
```

### 📦 Function Parameters with Destructuring

Super handy for functions with many options!

```javascript
// Without destructuring
function createUser(name, email, age, isAdmin) {
    // Lots of parameters to remember in order!
}

// With destructuring ✨
function createUser({ name, email, age = 18, isAdmin = false }) {
    console.log(`Creating user: ${name}, ${email}, Age: ${age}`);
}

// Call with object - order doesn't matter!
createUser({
    email: "alice@mail.com",
    name: "Alice",
    age: 25
});
```

---

## 🛠️ Useful Object Methods

### `Object.keys()` - Get All Keys

```javascript
const person = { name: "Dana", age: 28, city: "LA" };

const keys = Object.keys(person);
console.log(keys);  // ["name", "age", "city"]

// Iterate over keys
Object.keys(person).forEach(key => {
    console.log(`${key}: ${person[key]}`);
});
```

### `Object.values()` - Get All Values

```javascript
const values = Object.values(person);
console.log(values);  // ["Dana", 28, "LA"]
```

### `Object.entries()` - Get Key-Value Pairs

```javascript
const entries = Object.entries(person);
console.log(entries);
// [["name", "Dana"], ["age", 28], ["city", "LA"]]

// Perfect for iteration with destructuring
for (const [key, value] of Object.entries(person)) {
    console.log(`${key}: ${value}`);
}
```

### `Object.assign()` - Merge Objects

```javascript
const defaults = { theme: "light", language: "en" };
const userSettings = { theme: "dark" };

const settings = Object.assign({}, defaults, userSettings);
console.log(settings);  // { theme: "dark", language: "en" }

// Spread operator is cleaner! ✨
const settings2 = { ...defaults, ...userSettings };
console.log(settings2);  // { theme: "dark", language: "en" }
```

---

## 🔒 Object Shortcuts

### Shorthand Properties

```javascript
const name = "Eve";
const age = 22;

// Without shorthand
const user1 = { name: name, age: age };

// With shorthand ✨
const user2 = { name, age };

console.log(user2);  // { name: "Eve", age: 22 }
```

### Shorthand Methods

```javascript
// Without shorthand
const obj1 = {
    greet: function() {
        return "Hello!";
    }
};

// With shorthand ✨
const obj2 = {
    greet() {
        return "Hello!";
    }
};
```

### Computed Property Names

```javascript
const key = "dynamicProperty";
const value = "dynamicValue";

const obj = {
    [key]: value,
    [`${key}2`]: "another value"
};

console.log(obj);
// { dynamicProperty: "dynamicValue", dynamicProperty2: "another value" }
```

---

## 🔄 Spread Operator with Objects

```javascript
const person = { name: "Frank", age: 30 };

// Shallow copy
const copy = { ...person };

// Merge objects
const employee = { 
    ...person, 
    role: "Developer",
    age: 31  // Overwrites the age from person
};

console.log(employee);
// { name: "Frank", age: 31, role: "Developer" }
```

---

## 💡 Pro Tips

1. **Use destructuring** in function parameters for cleaner APIs
2. **Prefer spread** over `Object.assign()` for merging
3. **Use computed properties** for dynamic keys
4. **Avoid arrow functions** for object methods
5. **Check if property exists**: `"key" in object` or `object.hasOwnProperty("key")`

---

## ⚠️ Common Mistakes

### ❌ Mutating when you shouldn't
```javascript
const original = { a: 1 };
const copy = original;  // Both point to same object!
copy.a = 2;
console.log(original.a);  // 2 😱

// Correct: Create actual copy
const trueCopy = { ...original };
```

### ❌ Using arrow functions for methods
```javascript
// Wrong
const obj = {
    value: 42,
    getValue: () => this.value  // `this` is not the object!
};

// Correct
const obj = {
    value: 42,
    getValue() { return this.value; }
};
```

---

## ✅ Try It Yourself

### Exercise 1: Person Object
Create a person object with methods:

```javascript
const person = {
    firstName: "John",
    lastName: "Doe",
    
    // Add method: returns "John Doe"
    getFullName() {
        // Your code
    },
    
    // Add method: returns "Hello, I'm John Doe!"
    introduce() {
        // Your code
    }
};
```

### Exercise 2: Shopping Cart
Implement a shopping cart:

```javascript
const cart = {
    items: [],
    
    addItem(name, price, quantity = 1) {
        // Add item to items array
    },
    
    getTotal() {
        // Return total price of all items
    },
    
    getItemCount() {
        // Return total number of items
    }
};

cart.addItem("Shirt", 25, 2);
cart.addItem("Pants", 40);
console.log(cart.getTotal());      // 90
console.log(cart.getItemCount());  // 3
```

---

## 🧪 Mini-Project: Contact Book

```javascript
const contactBook = {
    contacts: [],
    
    addContact(name, email, phone) {
        const contact = {
            id: Date.now(),
            name,
            email,
            phone,
            createdAt: new Date().toISOString()
        };
        this.contacts.push(contact);
        return contact;
    },
    
    findByName(searchName) {
        return this.contacts.filter(c => 
            c.name.toLowerCase().includes(searchName.toLowerCase())
        );
    },
    
    findByEmail(email) {
        return this.contacts.find(c => c.email === email);
    },
    
    deleteContact(id) {
        const index = this.contacts.findIndex(c => c.id === id);
        if (index !== -1) {
            return this.contacts.splice(index, 1)[0];
        }
        return null;
    },
    
    getAllContacts() {
        return [...this.contacts];  // Return copy
    }
};

// Test it!
contactBook.addContact("Alice", "alice@mail.com", "555-0001");
contactBook.addContact("Bob", "bob@mail.com", "555-0002");
contactBook.addContact("Alice Smith", "asmith@mail.com", "555-0003");

console.log(contactBook.findByName("Alice"));
console.log(contactBook.getAllContacts());
```

---

## 🏆 Checkpoint

Before moving on, make sure you can:
- [ ] Create objects with properties and methods
- [ ] Access properties using dot and bracket notation
- [ ] Understand when to use `this`
- [ ] Destructure objects in variables and function parameters
- [ ] Use `Object.keys()`, `Object.values()`, `Object.entries()`
- [ ] Copy and merge objects with spread operator

---

## 📚 What's Next?

Now let's bring it all together and make web pages interactive!

**Next up**: [DOM Manipulation](./03-DOM-Manipulation.md)

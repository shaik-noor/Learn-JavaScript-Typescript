# 🧬 Prototypes & Classes

> 💡 **Why This Matters**: JavaScript's object system is built on prototypes - understanding them is key to mastering the language. Classes are the modern, cleaner way to work with prototypes.

---

## 🎯 Learning Objectives

By the end of this lesson, you will be able to:
- Understand prototype-based inheritance
- Create classes with constructors and methods
- Use inheritance with `extends` and `super`
- Apply access modifiers (public, private)
- Work with static methods and properties
- Use getters and setters

---

## ⏱️ Estimated Time: 50 minutes

---

## 🔗 Understanding Prototypes

Every JavaScript object has a hidden link to another object called its **prototype**. When you access a property, JavaScript looks up the prototype chain.

### The Prototype Chain

```javascript
const animal = {
    isAlive: true,
    eat() {
        console.log("Eating...");
    }
};

const dog = Object.create(animal);
dog.breed = "Labrador";
dog.bark = function() {
    console.log("Woof!");
};

console.log(dog.breed);    // "Labrador" (own property)
console.log(dog.isAlive);  // true (from prototype)
dog.eat();                 // "Eating..." (from prototype)
dog.bark();                // "Woof!" (own method)
```

### Visualizing the Chain

```
dog object
├── breed: "Labrador"
├── bark: function()
└── [[Prototype]] → animal object
                    ├── isAlive: true
                    ├── eat: function()
                    └── [[Prototype]] → Object.prototype
                                        ├── toString()
                                        ├── hasOwnProperty()
                                        └── [[Prototype]] → null
```

### Checking the Prototype

```javascript
console.log(Object.getPrototypeOf(dog) === animal);  // true
console.log(dog.hasOwnProperty('breed'));   // true (own property)
console.log(dog.hasOwnProperty('isAlive')); // false (inherited)
console.log('isAlive' in dog);              // true (anywhere in chain)
```

---

## 🏗️ Constructor Functions (Old Way)

Before ES6 classes, we used constructor functions:

```javascript
// Constructor function (capital letter by convention)
function Person(name, age) {
    this.name = name;
    this.age = age;
}

// Methods on prototype (shared by all instances)
Person.prototype.greet = function() {
    console.log(`Hi, I'm ${this.name}!`);
};

Person.prototype.celebrateBirthday = function() {
    this.age++;
    console.log(`Happy birthday! Now ${this.age} years old.`);
};

// Create instances
const alice = new Person("Alice", 25);
const bob = new Person("Bob", 30);

alice.greet();  // "Hi, I'm Alice!"
bob.greet();    // "Hi, I'm Bob!"

// Both share the same method
console.log(alice.greet === bob.greet);  // true (same function!)
```

---

## 📦 ES6 Classes (Modern Way)

Classes are "syntactic sugar" over prototypes - cleaner, but same underneath!

### Basic Class

```javascript
class Person {
    // Constructor - called when using 'new'
    constructor(name, age) {
        this.name = name;
        this.age = age;
    }
    
    // Methods (automatically on prototype)
    greet() {
        console.log(`Hi, I'm ${this.name}!`);
    }
    
    celebrateBirthday() {
        this.age++;
        console.log(`Happy birthday! Now ${this.age} years old.`);
    }
}

const alice = new Person("Alice", 25);
alice.greet();  // "Hi, I'm Alice!"
alice.celebrateBirthday();  // "Happy birthday! Now 26 years old."
```

### Class Expressions

```javascript
// Named class expression
const Animal = class Animal {
    constructor(name) {
        this.name = name;
    }
};

// Anonymous class expression
const Vehicle = class {
    constructor(type) {
        this.type = type;
    }
};
```

---

## 🧬 Inheritance with `extends`

Create specialized classes that inherit from a parent:

```javascript
class Animal {
    constructor(name) {
        this.name = name;
        this.isAlive = true;
    }
    
    eat() {
        console.log(`${this.name} is eating.`);
    }
    
    sleep() {
        console.log(`${this.name} is sleeping. 💤`);
    }
}

class Dog extends Animal {
    constructor(name, breed) {
        super(name);  // MUST call parent constructor first!
        this.breed = breed;
    }
    
    // New method
    bark() {
        console.log(`${this.name} says: Woof! 🐕`);
    }
    
    // Override parent method
    eat() {
        console.log(`${this.name} is munching on kibble.`);
    }
}

class Cat extends Animal {
    constructor(name, color) {
        super(name);
        this.color = color;
    }
    
    meow() {
        console.log(`${this.name} says: Meow! 🐱`);
    }
    
    // Call parent method AND add behavior
    sleep() {
        super.sleep();  // Call parent's sleep
        console.log(`${this.name} purrs softly...`);
    }
}

const max = new Dog("Max", "Golden Retriever");
const whiskers = new Cat("Whiskers", "Orange");

max.eat();     // "Max is munching on kibble." (overridden)
max.sleep();   // "Max is sleeping. 💤" (inherited)
max.bark();    // "Max says: Woof! 🐕" (own method)

whiskers.eat();    // "Whiskers is eating." (inherited)
whiskers.sleep();  // "Whiskers is sleeping. 💤" + "Whiskers purrs softly..."
whiskers.meow();   // "Whiskers says: Meow! 🐱"
```

---

## 🔒 Private Fields and Methods (ES2022)

True private members using `#` prefix:

```javascript
class BankAccount {
    // Private fields (cannot access outside class)
    #balance;
    #transactionHistory = [];
    
    constructor(initialBalance) {
        this.#balance = initialBalance;
    }
    
    // Private method
    #recordTransaction(type, amount) {
        this.#transactionHistory.push({
            type,
            amount,
            date: new Date(),
            balance: this.#balance
        });
    }
    
    // Public methods
    deposit(amount) {
        if (amount <= 0) throw new Error("Invalid amount");
        this.#balance += amount;
        this.#recordTransaction('deposit', amount);
        return this.#balance;
    }
    
    withdraw(amount) {
        if (amount > this.#balance) throw new Error("Insufficient funds");
        this.#balance -= amount;
        this.#recordTransaction('withdrawal', amount);
        return this.#balance;
    }
    
    getBalance() {
        return this.#balance;
    }
    
    getHistory() {
        return [...this.#transactionHistory];  // Return copy
    }
}

const account = new BankAccount(1000);
account.deposit(500);
account.withdraw(200);

console.log(account.getBalance());  // 1300
console.log(account.getHistory());  // [{ type: 'deposit', ... }, ...]

// Cannot access private fields!
// console.log(account.#balance);  // SyntaxError!
// account.#recordTransaction();   // SyntaxError!
```

---

## 📊 Static Methods and Properties

Belong to the class itself, not instances:

```javascript
class MathUtils {
    // Static property
    static PI = 3.14159;
    
    // Static methods
    static add(a, b) {
        return a + b;
    }
    
    static multiply(a, b) {
        return a * b;
    }
    
    static circleArea(radius) {
        return MathUtils.PI * radius * radius;
    }
}

// Called on the CLASS, not an instance
console.log(MathUtils.PI);           // 3.14159
console.log(MathUtils.add(5, 3));    // 8
console.log(MathUtils.circleArea(5)); // 78.53975

// const math = new MathUtils();
// math.add(5, 3);  // ❌ Error! Static methods aren't on instances
```

### Factory Pattern with Static Methods

```javascript
class User {
    constructor(name, email, role) {
        this.name = name;
        this.email = email;
        this.role = role;
        this.createdAt = new Date();
    }
    
    // Static factory methods
    static createAdmin(name, email) {
        return new User(name, email, 'admin');
    }
    
    static createModerator(name, email) {
        return new User(name, email, 'moderator');
    }
    
    static createUser(name, email) {
        return new User(name, email, 'user');
    }
    
    static fromJSON(json) {
        const data = JSON.parse(json);
        return new User(data.name, data.email, data.role);
    }
}

const admin = User.createAdmin("Alice", "alice@mail.com");
const user = User.createUser("Bob", "bob@mail.com");
const restored = User.fromJSON('{"name":"Charlie","email":"c@mail.com","role":"user"}');
```

---

## 🎯 Getters and Setters

Computed properties with validation:

```javascript
class Temperature {
    #celsius;
    
    constructor(celsius) {
        this.celsius = celsius;  // Uses setter
    }
    
    // Getter - access like a property
    get celsius() {
        return this.#celsius;
    }
    
    // Setter - with validation
    set celsius(value) {
        if (value < -273.15) {
            throw new Error("Temperature below absolute zero!");
        }
        this.#celsius = value;
    }
    
    // Computed property - getter only
    get fahrenheit() {
        return (this.#celsius * 9/5) + 32;
    }
    
    get kelvin() {
        return this.#celsius + 273.15;
    }
    
    // Allow setting by Fahrenheit
    set fahrenheit(value) {
        this.celsius = (value - 32) * 5/9;  // Uses celsius setter
    }
}

const temp = new Temperature(25);
console.log(temp.celsius);     // 25
console.log(temp.fahrenheit);  // 77
console.log(temp.kelvin);      // 298.15

temp.fahrenheit = 100;         // Set via Fahrenheit
console.log(temp.celsius);     // 37.78

// temp.celsius = -300;        // Error! Below absolute zero
```

---

## 🎮 Real-World Example: Game Character System

```javascript
class Character {
    #health;
    #maxHealth;
    
    constructor(name, maxHealth, attackPower) {
        this.name = name;
        this.#maxHealth = maxHealth;
        this.#health = maxHealth;
        this.attackPower = attackPower;
        this.isAlive = true;
    }
    
    get health() {
        return this.#health;
    }
    
    get healthPercentage() {
        return Math.round((this.#health / this.#maxHealth) * 100);
    }
    
    attack(target) {
        if (!this.isAlive) {
            console.log(`${this.name} is dead and cannot attack!`);
            return;
        }
        console.log(`${this.name} attacks ${target.name} for ${this.attackPower} damage!`);
        target.takeDamage(this.attackPower);
    }
    
    takeDamage(amount) {
        this.#health = Math.max(0, this.#health - amount);
        console.log(`${this.name} takes ${amount} damage! Health: ${this.#health}/${this.#maxHealth}`);
        
        if (this.#health <= 0) {
            this.die();
        }
    }
    
    heal(amount) {
        if (!this.isAlive) {
            console.log(`${this.name} is dead and cannot be healed!`);
            return;
        }
        this.#health = Math.min(this.#maxHealth, this.#health + amount);
        console.log(`${this.name} heals for ${amount}! Health: ${this.#health}/${this.#maxHealth}`);
    }
    
    die() {
        this.isAlive = false;
        console.log(`💀 ${this.name} has been defeated!`);
    }
}

class Warrior extends Character {
    constructor(name) {
        super(name, 150, 20);  // High health, medium attack
        this.armor = 10;
    }
    
    takeDamage(amount) {
        const reducedDamage = Math.max(0, amount - this.armor);
        console.log(`${this.name}'s armor blocks ${this.armor} damage!`);
        super.takeDamage(reducedDamage);
    }
    
    shieldBash(target) {
        console.log(`${this.name} bashes ${target.name} with their shield!`);
        target.takeDamage(15);
    }
}

class Mage extends Character {
    #mana;
    
    constructor(name) {
        super(name, 80, 10);  // Low health, low base attack
        this.#mana = 100;
    }
    
    get mana() {
        return this.#mana;
    }
    
    fireball(target) {
        if (this.#mana < 20) {
            console.log(`${this.name} doesn't have enough mana!`);
            return;
        }
        this.#mana -= 20;
        console.log(`🔥 ${this.name} casts Fireball!`);
        target.takeDamage(40);
    }
    
    healSpell(target) {
        if (this.#mana < 15) {
            console.log(`${this.name} doesn't have enough mana!`);
            return;
        }
        this.#mana -= 15;
        console.log(`✨ ${this.name} casts Heal on ${target.name}!`);
        target.heal(30);
    }
}

// Battle simulation!
const warrior = new Warrior("Thorin");
const mage = new Mage("Gandalf");
const enemy = new Character("Goblin", 60, 12);

console.log("\n⚔️ BATTLE START!\n");

mage.fireball(enemy);      // 40 damage
warrior.attack(enemy);     // 20 damage
// Goblin is defeated!

enemy.attack(warrior);     // Dead enemy can't attack

mage.healSpell(warrior);   // Heal the warrior
console.log(`Warrior health: ${warrior.healthPercentage}%`);
```

---

## 💡 Pro Tips

1. **Use classes** for cleaner, more readable OOP code
2. **Use `#` for private** when you need true privacy
3. **Use `static`** for utility methods that don't need instance data
4. **Use getters** for computed properties
5. **Use setters** for validation
6. **Favor composition over inheritance** for complex systems

---

## ⚠️ Common Mistakes

### ❌ Forgetting `super()` in subclass constructor
```javascript
class Child extends Parent {
    constructor(name) {
        // super();  // Forgot this!
        this.name = name;  // ReferenceError!
    }
}
```

### ❌ Arrow functions in class methods (no `this`)
```javascript
class Wrong {
    name = "Test";
    
    // Arrow function in object method context
    greet = () => {
        console.log(this.name);  // Works here, but be careful!
    }
}
```

---

## ✅ Try It Yourself

### Exercise: Build a Vehicle Hierarchy

```javascript
// Create:
// 1. Vehicle base class (brand, model, year, start(), stop())
// 2. Car extends Vehicle (numDoors, honk())
// 3. Motorcycle extends Vehicle (engineCC, wheelie())

// Both should override start() to add vehicle-specific messages
```

---

## 🏆 Checkpoint

Before moving on, make sure you can:
- [ ] Explain prototypal inheritance
- [ ] Create classes with constructors and methods
- [ ] Use `extends` and `super` for inheritance
- [ ] Create private fields with `#`
- [ ] Use static methods and properties
- [ ] Implement getters and setters

---

## 📚 What's Next?

Now let's understand how JavaScript handles async operations internally!

**Next up**: [The Event Loop](./04-Event-Loop.md)

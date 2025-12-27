# 🏗️ TypeScript Classes

> 💡 **Why This Matters**: TypeScript enhances JavaScript classes with access modifiers, parameter properties, and abstract classes - making OOP more robust and maintainable!

---

## 🎯 Learning Objectives

By the end of this lesson, you will be able to:
- Use access modifiers (public, private, protected)
- Create parameter properties for cleaner constructors
- Implement interfaces with classes
- Use abstract classes
- Add static members
- Apply getters and setters

---

## ⏱️ Estimated Time: 45 minutes

---

## 📦 Basic Class Structure

```typescript
class User {
    // Properties with types
    name: string;
    email: string;
    age: number;
    
    // Constructor
    constructor(name: string, email: string, age: number) {
        this.name = name;
        this.email = email;
        this.age = age;
    }
    
    // Methods
    greet(): string {
        return `Hello, I'm ${this.name}!`;
    }
    
    getInfo(): string {
        return `${this.name} (${this.email}) - Age: ${this.age}`;
    }
}

const user = new User("Alice", "alice@mail.com", 25);
console.log(user.greet());     // "Hello, I'm Alice!"
console.log(user.getInfo());   // "Alice (alice@mail.com) - Age: 25"
```

---

## 🔒 Access Modifiers

Control visibility of properties and methods.

### `public` - Accessible Everywhere (Default)

```typescript
class Example {
    public name: string;  // Accessible anywhere
    
    constructor(name: string) {
        this.name = name;
    }
}

const ex = new Example("Test");
console.log(ex.name);  // ✓ "Test"
ex.name = "Changed";   // ✓ Allowed
```

### `private` - Only Inside the Class

```typescript
class BankAccount {
    private balance: number;  // Only accessible inside this class
    
    constructor(initialBalance: number) {
        this.balance = initialBalance;
    }
    
    deposit(amount: number): void {
        if (amount > 0) {
            this.balance += amount;  // ✓ Can access inside class
        }
    }
    
    withdraw(amount: number): boolean {
        if (amount > 0 && amount <= this.balance) {
            this.balance -= amount;
            return true;
        }
        return false;
    }
    
    getBalance(): number {
        return this.balance;  // ✓ Can access inside class
    }
}

const account = new BankAccount(1000);
account.deposit(500);
console.log(account.getBalance());  // ✓ 1500
// console.log(account.balance);   // ❌ Error: Property 'balance' is private
```

### `protected` - Inside Class AND Subclasses

```typescript
class Animal {
    protected name: string;  // Accessible in subclasses
    
    constructor(name: string) {
        this.name = name;
    }
    
    protected makeSound(sound: string): void {
        console.log(`${this.name} says: ${sound}`);
    }
}

class Dog extends Animal {
    private breed: string;
    
    constructor(name: string, breed: string) {
        super(name);
        this.breed = breed;
    }
    
    bark(): void {
        // ✓ Can access protected members from parent
        this.makeSound("Woof!");
        console.log(`${this.name} is a ${this.breed}`);
    }
}

const dog = new Dog("Max", "Labrador");
dog.bark();  // ✓ Works
// dog.name;  // ❌ Error: Property 'name' is protected
// dog.makeSound("Woof");  // ❌ Error: Property 'makeSound' is protected
```

### Access Modifiers Summary

| Modifier | Class | Subclass | Outside |
|----------|-------|----------|---------|
| `public` | ✅ | ✅ | ✅ |
| `protected` | ✅ | ✅ | ❌ |
| `private` | ✅ | ❌ | ❌ |

---

## ⚡ Parameter Properties (Shorthand)

Declare and initialize properties in one step:

```typescript
// ❌ Verbose way
class UserVerbose {
    private id: number;
    public name: string;
    readonly email: string;
    
    constructor(id: number, name: string, email: string) {
        this.id = id;
        this.name = name;
        this.email = email;
    }
}

// ✅ Parameter properties (cleaner!)
class User {
    constructor(
        private id: number,
        public name: string,
        readonly email: string
    ) {
        // Properties automatically created and assigned!
    }
    
    getId(): number {
        return this.id;
    }
}

const user = new User(1, "Alice", "alice@mail.com");
console.log(user.name);   // ✓ "Alice"
console.log(user.email);  // ✓ "alice@mail.com"
console.log(user.getId()); // ✓ 1
// console.log(user.id);  // ❌ Error: 'id' is private
// user.email = "new@mail.com";  // ❌ Error: readonly
```

---

## 🎭 Readonly Properties

Cannot be modified after initialization:

```typescript
class Config {
    readonly apiUrl: string;
    readonly maxRetries: number;
    
    constructor(apiUrl: string, maxRetries: number) {
        this.apiUrl = apiUrl;
        this.maxRetries = maxRetries;
    }
}

const config = new Config("https://api.example.com", 3);
// config.apiUrl = "https://other.com";  // ❌ Error!
```

---

## 📋 Implementing Interfaces

Classes can implement interfaces to ensure they have required structure:

```typescript
interface Printable {
    print(): void;
}

interface Serializable {
    serialize(): string;
}

// Single interface
class Document implements Printable {
    constructor(public content: string) {}
    
    print(): void {
        console.log(this.content);
    }
}

// Multiple interfaces
class Report implements Printable, Serializable {
    constructor(
        public title: string,
        public data: object
    ) {}
    
    print(): void {
        console.log(`Report: ${this.title}`);
        console.log(JSON.stringify(this.data, null, 2));
    }
    
    serialize(): string {
        return JSON.stringify({
            title: this.title,
            data: this.data
        });
    }
}

const report = new Report("Sales Q4", { sales: 50000 });
report.print();
console.log(report.serialize());
```

---

## 🎨 Abstract Classes

Base classes that cannot be instantiated directly - only extended:

```typescript
abstract class Shape {
    constructor(protected color: string) {}
    
    // Abstract method - MUST be implemented by subclasses
    abstract getArea(): number;
    abstract getPerimeter(): number;
    
    // Regular method - inherited as-is
    describe(): string {
        return `A ${this.color} shape with area ${this.getArea()}`;
    }
}

class Rectangle extends Shape {
    constructor(
        color: string,
        private width: number,
        private height: number
    ) {
        super(color);
    }
    
    getArea(): number {
        return this.width * this.height;
    }
    
    getPerimeter(): number {
        return 2 * (this.width + this.height);
    }
}

class Circle extends Shape {
    constructor(
        color: string,
        private radius: number
    ) {
        super(color);
    }
    
    getArea(): number {
        return Math.PI * this.radius ** 2;
    }
    
    getPerimeter(): number {
        return 2 * Math.PI * this.radius;
    }
}

// const shape = new Shape("red");  // ❌ Cannot create instance of abstract class

const rect = new Rectangle("blue", 10, 5);
console.log(rect.describe());     // "A blue shape with area 50"
console.log(rect.getPerimeter()); // 30

const circle = new Circle("red", 7);
console.log(circle.describe());   // "A red shape with area 153.94..."
```

---

## 📊 Static Members

Belong to the class itself, not instances:

```typescript
class MathHelper {
    static PI = 3.14159;
    static E = 2.71828;
    
    static circleArea(radius: number): number {
        return MathHelper.PI * radius ** 2;
    }
    
    static factorial(n: number): number {
        if (n <= 1) return 1;
        return n * MathHelper.factorial(n - 1);
    }
}

// Called on the class, not instance
console.log(MathHelper.PI);            // 3.14159
console.log(MathHelper.circleArea(5)); // 78.53975
console.log(MathHelper.factorial(5));  // 120

// Singleton pattern with static
class Database {
    private static instance: Database;
    
    private constructor() {
        console.log("Database connected");
    }
    
    static getInstance(): Database {
        if (!Database.instance) {
            Database.instance = new Database();
        }
        return Database.instance;
    }
    
    query(sql: string): void {
        console.log(`Executing: ${sql}`);
    }
}

const db1 = Database.getInstance();  // "Database connected"
const db2 = Database.getInstance();  // (no output - reuses existing)
console.log(db1 === db2);  // true
```

---

## 🎛️ Getters and Setters

Computed properties with optional validation:

```typescript
class Temperature {
    private _celsius: number;
    
    constructor(celsius: number) {
        this._celsius = celsius;
    }
    
    // Getter
    get celsius(): number {
        return this._celsius;
    }
    
    // Setter with validation
    set celsius(value: number) {
        if (value < -273.15) {
            throw new Error("Temperature below absolute zero!");
        }
        this._celsius = value;
    }
    
    // Computed getter (no setter = readonly)
    get fahrenheit(): number {
        return (this._celsius * 9/5) + 32;
    }
    
    get kelvin(): number {
        return this._celsius + 273.15;
    }
}

const temp = new Temperature(25);

console.log(temp.celsius);     // 25 (uses getter)
console.log(temp.fahrenheit);  // 77
console.log(temp.kelvin);      // 298.15

temp.celsius = 30;             // Uses setter
console.log(temp.fahrenheit);  // 86

// temp.celsius = -300;        // ❌ Error: Temperature below absolute zero!
// temp.fahrenheit = 100;      // ❌ Error: No setter (read-only)
```

---

## 🎮 Real-World Example: Game Character System

```typescript
abstract class Character {
    protected health: number;
    
    constructor(
        public readonly name: string,
        protected maxHealth: number,
        public attackPower: number
    ) {
        this.health = maxHealth;
    }
    
    get currentHealth(): number {
        return this.health;
    }
    
    get isAlive(): boolean {
        return this.health > 0;
    }
    
    takeDamage(amount: number): void {
        this.health = Math.max(0, this.health - amount);
        console.log(`${this.name} takes ${amount} damage! HP: ${this.health}/${this.maxHealth}`);
        
        if (!this.isAlive) {
            console.log(`💀 ${this.name} has been defeated!`);
        }
    }
    
    heal(amount: number): void {
        if (!this.isAlive) {
            console.log(`${this.name} is dead and cannot heal!`);
            return;
        }
        this.health = Math.min(this.maxHealth, this.health + amount);
        console.log(`${this.name} heals for ${amount}! HP: ${this.health}/${this.maxHealth}`);
    }
    
    abstract specialAbility(target?: Character): void;
}

class Warrior extends Character {
    private armor: number;
    
    constructor(name: string) {
        super(name, 150, 20);
        this.armor = 10;
    }
    
    takeDamage(amount: number): void {
        const reduced = Math.max(0, amount - this.armor);
        console.log(`${this.name}'s armor blocks ${this.armor} damage!`);
        super.takeDamage(reduced);
    }
    
    specialAbility(target: Character): void {
        console.log(`⚔️ ${this.name} uses Shield Bash!`);
        target.takeDamage(this.attackPower * 1.5);
    }
}

class Mage extends Character {
    private mana: number = 100;
    
    constructor(name: string) {
        super(name, 80, 10);
    }
    
    specialAbility(target: Character): void {
        if (this.mana < 20) {
            console.log(`${this.name} doesn't have enough mana!`);
            return;
        }
        this.mana -= 20;
        console.log(`🔥 ${this.name} casts Fireball! (Mana: ${this.mana})`);
        target.takeDamage(50);
    }
}

// Battle!
const warrior = new Warrior("Thorin");
const mage = new Mage("Gandalf");
const enemy = new Warrior("Orc");

mage.specialAbility(enemy);   // Fireball for 50 damage
warrior.specialAbility(enemy); // Shield Bash for 30 damage
enemy.takeDamage(20);         // Additional damage
```

---

## 💡 Pro Tips

1. **Use parameter properties** for cleaner constructors
2. **Default to `private`** and expose only what's needed
3. **Use `readonly`** for immutable properties
4. **Abstract classes** for shared behavior with required customization
5. **Prefer composition** over deep inheritance hierarchies

---

## ✅ Try It Yourself

### Exercise: Build a Vehicle System

```typescript
// Create an abstract Vehicle class with:
// - protected brand and model
// - abstract start() method
// - abstract stop() method
// - regular drive(distance) method that logs driving

// Create Car and Motorcycle classes that:
// - Extend Vehicle
// - Have unique properties (Car: numDoors, Motorcycle: hasSidecar)
// - Implement start/stop with unique messages

abstract class Vehicle {
    // Your code here
}

class Car extends Vehicle {
    // Your code here
}

class Motorcycle extends Vehicle {
    // Your code here
}
```

---

## 🏆 Checkpoint

Before moving on, make sure you can:
- [ ] Use public, private, and protected modifiers
- [ ] Write parameter properties
- [ ] Implement interfaces with classes
- [ ] Create and extend abstract classes
- [ ] Use static members
- [ ] Implement getters and setters

---

## 📚 What's Next?

Now let's learn about one of TypeScript's most powerful features!

**Next up**: [Generics](./03-Generics-Intro.md)

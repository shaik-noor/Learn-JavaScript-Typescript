# 🔧 TypeScript Setup & Configuration

> 💡 **Why TypeScript?** TypeScript catches bugs at compile time that would only appear at runtime in JavaScript. Companies like Microsoft, Google, and Airbnb use it for large-scale applications because it makes code safer and easier to maintain.

---

## 🎯 Learning Objectives

By the end of this lesson, you will be able to:
- Install TypeScript globally and locally
- Compile TypeScript to JavaScript
- Configure the TypeScript compiler with `tsconfig.json`
- Set up a professional TypeScript project
- Use TypeScript with VS Code effectively

---

## ⏱️ Estimated Time: 30 minutes

---

## 🤔 What is TypeScript?

TypeScript is JavaScript with **types**. It's a superset of JavaScript - all valid JS is valid TS!

```
┌─────────────────────────────────────────┐
│               TypeScript                │
│   ┌─────────────────────────────────┐   │
│   │          JavaScript             │   │
│   │     +                           │   │
│   │     • Static Types              │   │
│   │     • Interfaces                │   │
│   │     • Generics                  │   │
│   │     • Enums                     │   │
│   │     • And more...              │   │
│   └─────────────────────────────────┘   │
└─────────────────────────────────────────┘
```

**The workflow:**
1. You write `.ts` files
2. TypeScript compiles them to `.js` files
3. The JavaScript runs in browsers/Node.js

---

## 📦 Installation

### Prerequisites
You need Node.js installed. Check with:
```bash
node --version
npm --version
```

### Install TypeScript

**Globally** (available everywhere):
```bash
npm install -g typescript
```

**Locally** (project-specific - recommended):
```bash
npm init -y
npm install typescript --save-dev
```

**Verify installation:**
```bash
tsc --version
# Output: Version 5.x.x
```

---

## 🚀 Your First TypeScript File

### 1. Create a File

Create `hello.ts`:

```typescript
// hello.ts
function greet(name: string): string {
    return `Hello, ${name}!`;
}

const message = greet("TypeScript");
console.log(message);

// Try this - TypeScript will catch the error!
// greet(42);  // ❌ Error: Argument of type 'number' is not assignable to parameter of type 'string'
```

### 2. Compile It

```bash
tsc hello.ts
```

This creates `hello.js`:

```javascript
// hello.js (output)
function greet(name) {
    return "Hello, " + name + "!";
}
var message = greet("TypeScript");
console.log(message);
```

### 3. Run It

```bash
node hello.js
# Output: Hello, TypeScript!
```

---

## ⚙️ The tsconfig.json File

Instead of passing options to `tsc` each time, use a configuration file.

### Generate a Config

```bash
tsc --init
```

This creates `tsconfig.json` with many options. Here's a clean starting point:

```json
{
  "compilerOptions": {
    // JavaScript Output
    "target": "ES2020",          // Output JS version
    "module": "commonjs",        // Module system (commonjs for Node)
    "outDir": "./dist",          // Output folder
    "rootDir": "./src",          // Source folder
    
    // Type Checking (the good stuff!)
    "strict": true,              // Enable ALL strict checks
    "noImplicitAny": true,       // Error on implicit 'any'
    "strictNullChecks": true,    // Null safety
    
    // Module Resolution
    "esModuleInterop": true,     // Better import compatibility
    "resolveJsonModule": true,   // Allow importing .json files
    
    // Developer Experience
    "sourceMap": true,           // Generate .map files for debugging
    "declaration": true,         // Generate .d.ts files
    
    // Quality
    "noUnusedLocals": true,      // Error on unused variables
    "noUnusedParameters": true,  // Error on unused parameters
    "noImplicitReturns": true    // Error if not all paths return
  },
  "include": ["src/**/*"],       // Files to compile
  "exclude": ["node_modules"]    // Files to ignore
}
```

### Key Options Explained

| Option | What it does |
|--------|--------------|
| `target` | Which JavaScript version to output (ES5, ES6, ES2020, etc.) |
| `module` | Module system (commonjs for Node, ES6 for browsers) |
| `strict` | Enables all strict type checking - **always use this!** |
| `outDir` | Where compiled .js files go |
| `rootDir` | Where your .ts source files are |
| `sourceMap` | Creates .map files for debugging |

---

## 📁 Recommended Project Structure

```
my-project/
├── src/
│   ├── index.ts
│   ├── utils/
│   │   └── helpers.ts
│   └── models/
│       └── user.ts
├── dist/              # Compiled JS (gitignore this)
├── node_modules/
├── package.json
├── tsconfig.json
└── .gitignore
```

### .gitignore for TypeScript

```
node_modules/
dist/
*.js.map
```

---

## 🔄 Watch Mode

Automatically recompile on changes:

```bash
tsc --watch
# or
tsc -w
```

Now edit any `.ts` file and it recompiles instantly!

---

## 🏃 Running TypeScript Directly

Install `ts-node` to run `.ts` files without manual compilation:

```bash
npm install -D ts-node
```

Then run:
```bash
npx ts-node src/index.ts
```

For development, use `nodemon` + `ts-node`:

```bash
npm install -D nodemon ts-node
```

Add to `package.json`:

```json
{
  "scripts": {
    "dev": "nodemon --exec ts-node src/index.ts",
    "build": "tsc",
    "start": "node dist/index.js"
  }
}
```

---

## 💻 VS Code Setup

VS Code has excellent TypeScript support built-in!

### Recommended Extensions

1. **ESLint** - Linting
2. **Prettier** - Code formatting
3. **Error Lens** - Inline error display
4. **TypeScript Hero** - Import organization

### Settings for TypeScript

Add to `.vscode/settings.json`:

```json
{
  "typescript.preferences.importModuleSpecifier": "relative",
  "typescript.updateImportsOnFileMove.enabled": "always",
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "[typescript]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  }
}
```

### Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `Ctrl/Cmd + .` | Quick fix (auto-import, etc.) |
| `F12` | Go to definition |
| `Shift + F12` | Find all references |
| `F2` | Rename symbol |
| `Ctrl/Cmd + Space` | Trigger IntelliSense |

---

## 🛠️ Common tsconfig Scenarios

### For Node.js Project

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "commonjs",
    "lib": ["ES2020"],
    "strict": true,
    "esModuleInterop": true,
    "outDir": "./dist",
    "rootDir": "./src"
  }
}
```

### For React/Frontend Project

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "ESNext",
    "lib": ["DOM", "ES2020"],
    "jsx": "react-jsx",
    "strict": true,
    "moduleResolution": "node",
    "esModuleInterop": true
  }
}
```

### For a Library

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "ESNext",
    "declaration": true,
    "declarationMap": true,
    "strict": true,
    "outDir": "./dist"
  }
}
```

---

## 🔧 Troubleshooting

### Error: Cannot find module 'xxx'

```bash
# Install type definitions
npm install -D @types/node
npm install -D @types/express  # For Express, etc.
```

### Error: 'any' type

Either add an explicit type or disable the check (not recommended):

```typescript
// Option 1: Add type
let data: unknown = getValue();

// Option 2: Assert type (if you're sure)
let data = getValue() as string;

// Option 3: Disable check (last resort!)
// @ts-ignore
let data = getValue();
```

### Error: Could not find declaration file

Create a `.d.ts` file or use `require`:

```typescript
// For modules without types
declare module 'untyped-package';

// Or use require
const pkg = require('untyped-package');
```

---

## 💡 Pro Tips

1. **Always use `strict: true`** - It catches more bugs!
2. **Never use `any`** unless absolutely necessary
3. **Install `@types/*` packages** for third-party libraries
4. **Use VS Code** - Best TypeScript IDE experience
5. **Use `ts-node` for development** - Faster iteration

---

## ✅ Try It Yourself

### Exercise: Project Setup

Create a complete TypeScript project:

1. Create a new folder: `mkdir my-ts-project && cd my-ts-project`
2. Initialize npm: `npm init -y`
3. Install TypeScript: `npm install -D typescript ts-node @types/node`
4. Create tsconfig: `npx tsc --init`
5. Create folders: `mkdir src dist`
6. Create `src/index.ts`:

```typescript
interface User {
    name: string;
    age: number;
}

function greetUser(user: User): string {
    return `Hello, ${user.name}! You are ${user.age} years old.`;
}

const user: User = { name: "Alice", age: 25 };
console.log(greetUser(user));
```

7. Add scripts to `package.json`:
```json
"scripts": {
  "dev": "ts-node src/index.ts",
  "build": "tsc",
  "start": "node dist/index.js"
}
```

8. Run: `npm run dev`

---

## 🏆 Checkpoint

Before moving on, make sure you can:
- [ ] Install TypeScript globally and locally
- [ ] Compile .ts files to .js
- [ ] Create and configure tsconfig.json
- [ ] Use watch mode for development
- [ ] Set up a project with proper folder structure

---

## 📚 What's Next?

Now let's learn about TypeScript's type system!

**Next up**: [Basic Types](./02-Basic-Types.md)

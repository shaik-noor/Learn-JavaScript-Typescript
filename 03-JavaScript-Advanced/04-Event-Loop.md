# ⚙️ The Event Loop

> 💡 **Why This Matters**: Understanding the event loop is essential to understanding how JavaScript handles asynchronous operations. This knowledge helps you write better async code and debug timing issues. It's also a common interview topic!

---

## 🎯 Learning Objectives

By the end of this lesson, you will be able to:
- Explain how JavaScript is single-threaded yet non-blocking
- Understand the call stack, Web APIs, and task queues
- Differentiate between microtasks and macrotasks
- Predict the order of execution in async code
- Debug timing-related issues

---

## ⏱️ Estimated Time: 40 minutes

---

## 🧵 JavaScript is Single-Threaded

JavaScript runs on a **single thread** - it can only do one thing at a time. But wait... how does it handle timeouts, fetching data, and user interactions without freezing?

The answer: **The Event Loop!**

---

## 🏗️ The Key Components

### 1. Call Stack 📚

The call stack tracks what function is currently running.

```javascript
function multiply(a, b) {
    return a * b;
}

function square(n) {
    return multiply(n, n);
}

function printSquare(n) {
    const result = square(n);
    console.log(result);
}

printSquare(4);
```

**Stack visualization:**

```
Step 1: printSquare(4) added
   [printSquare]

Step 2: square(4) called
   [square]
   [printSquare]

Step 3: multiply(4, 4) called
   [multiply]
   [square]
   [printSquare]

Step 4: multiply returns 16
   [square]
   [printSquare]

Step 5: square returns 16
   [printSquare]

Step 6: console.log(16), then printSquare completes
   [] (empty)
```

---

### 2. Web APIs 🌐

Browser features that run **outside** the main JavaScript thread:
- `setTimeout` / `setInterval`
- `fetch` / `XMLHttpRequest`
- DOM events (click, scroll, etc.)
- `requestAnimationFrame`

When you call `setTimeout`, the timer runs in the browser, not in JS!

---

### 3. Task Queues 📋

When async operations complete, their callbacks wait in queues.

**Two types of queues:**

| Microtask Queue | Macrotask (Task) Queue |
|-----------------|------------------------|
| Higher priority | Lower priority |
| `Promise.then()` | `setTimeout` |
| `queueMicrotask()` | `setInterval` |
| `MutationObserver` | `setImmediate` (Node) |
| | I/O callbacks |
| | UI rendering |

---

### 4. The Event Loop 🔄

The event loop constantly checks:
1. Is the call stack empty?
2. If yes, first process ALL microtasks
3. Then process ONE macrotask
4. Repeat!

---

## 🎬 Visual Walkthrough

```javascript
console.log('Start');

setTimeout(() => {
    console.log('Timeout');
}, 0);

Promise.resolve().then(() => {
    console.log('Promise');
});

console.log('End');
```

**Step-by-step:**

```
1. console.log('Start') → Call Stack → Outputs "Start"

2. setTimeout(cb, 0) → Registers timer in Web APIs

3. Promise.resolve().then(cb) → Microtask added to Microtask Queue

4. console.log('End') → Call Stack → Outputs "End"

5. Call Stack is empty! Check Microtask Queue...
   → Promise callback runs → Outputs "Promise"

6. Microtask Queue empty! Check Macrotask Queue...
   → setTimeout callback runs → Outputs "Timeout"

OUTPUT: Start, End, Promise, Timeout
```

---

## 🧪 Test Your Understanding

**Predict the output:**

### Example 1: Basic

```javascript
console.log('1');

setTimeout(() => console.log('2'), 0);

console.log('3');

// Output: ?
```

<details>
<summary>Answer</summary>

```
1
3
2
```
setTimeout callback goes to macrotask queue, runs after sync code.
</details>

---

### Example 2: Promise vs setTimeout

```javascript
console.log('1');

setTimeout(() => console.log('2'), 0);

Promise.resolve().then(() => console.log('3'));

console.log('4');

// Output: ?
```

<details>
<summary>Answer</summary>

```
1
4
3
2
```
Microtasks (Promises) run before macrotasks (setTimeout).
</details>

---

### Example 3: Nested Microtasks

```javascript
Promise.resolve().then(() => {
    console.log('1');
    Promise.resolve().then(() => console.log('2'));
});

Promise.resolve().then(() => console.log('3'));

// Output: ?
```

<details>
<summary>Answer</summary>

```
1
3
2
```
First batch of microtasks: log 1, schedule 2, log 3.
Then remaining microtask: log 2.
</details>

---

### Example 4: The Tricky One 🤔

```javascript
console.log('1');

setTimeout(() => console.log('2'), 0);

Promise.resolve().then(() => {
    console.log('3');
    setTimeout(() => console.log('4'), 0);
}).then(() => console.log('5'));

setTimeout(() => console.log('6'), 0);

console.log('7');

// Output: ?
```

<details>
<summary>Answer</summary>

```
1
7
3
5
2
6
4
```

Explanation:
1. Sync: log 1
2. setTimeout cb1 → Macrotask Queue
3. Promise → Microtask Queue (logs 3, schedules cb2)
4. setTimeout cb3 → Macrotask Queue  
5. Sync: log 7
6. Stack empty! Process microtasks: log 3, schedules cb2, log 5
7. Process macrotasks one by one: log 2, log 6, log 4
</details>

---

## 🔬 Deep Dive: Microtasks vs Macrotasks

### Why Does Order Matter?

```javascript
// This can starve the macrotask queue!
function blockEverything() {
    Promise.resolve().then(() => {
        console.log('Microtask!');
        blockEverything();  // Infinite microtasks!
    });
}

// blockEverything();  // ⚠️ Would block UI forever!
```

Microtasks keep running until the queue is empty. Infinite microtasks = frozen browser!

---

## 🎨 requestAnimationFrame

Special timing for animations - runs before the browser repaints:

```javascript
console.log('1');

requestAnimationFrame(() => console.log('2 - rAF'));

setTimeout(() => console.log('3 - timeout'), 0);

Promise.resolve().then(() => console.log('4 - promise'));

console.log('5');

// Typical output: 1, 5, 4, 2, 3
// (rAF timing can vary slightly)
```

**Order:**
1. Sync code
2. Microtasks (Promises)
3. requestAnimationFrame (before repaint)
4. Macrotasks (setTimeout)

---

## 🔧 Practical Applications

### 1. Yielding to the Event Loop

Allow UI to update during heavy computation:

```javascript
// ❌ Bad: Blocks UI
function processLargeArray(items) {
    items.forEach(item => heavyProcessing(item));
}

// ✅ Good: Yields to event loop
async function processLargeArrayAsync(items) {
    for (const item of items) {
        heavyProcessing(item);
        
        // Yield every 100 items
        if (items.indexOf(item) % 100 === 0) {
            await new Promise(resolve => setTimeout(resolve, 0));
        }
    }
}
```

### 2. Ensuring DOM Update

```javascript
element.style.display = 'none';
// Manipulation happens...
element.style.display = 'block';

// Force browser to notice the change
void element.offsetHeight;  // Trigger reflow

// Or use setTimeout
element.style.display = 'none';
setTimeout(() => {
    element.style.display = 'block';
}, 0);
```

### 3. queueMicrotask for High-Priority Async

```javascript
// Runs after current sync code but before any setTimeout
queueMicrotask(() => {
    console.log('High priority async task');
});

// Same as Promise.resolve().then()
Promise.resolve().then(() => {
    console.log('Also high priority');
});
```

---

## 📊 Event Loop Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                        JavaScript Engine                     │
│  ┌─────────────────┐                  ┌─────────────────┐   │
│  │   Call Stack    │                  │     Heap        │   │
│  │                 │                  │   (Objects)     │   │
│  │   [function]    │                  │                 │   │
│  │   [function]    │                  │                 │   │
│  └────────┬────────┘                  └─────────────────┘   │
│           │                                                  │
└───────────┼──────────────────────────────────────────────────┘
            │
            ▼ Empty?
┌───────────────────────────────────────────────────────────────┐
│                         EVENT LOOP                             │
│                                                                │
│   1. Check if Call Stack is empty                              │
│   2. Process ALL Microtasks (Promises, queueMicrotask)         │
│   3. Process ONE Macrotask (setTimeout, I/O)                   │
│   4. Render (if needed)                                        │
│   5. Go to step 1                                              │
│                                                                │
└───────────────────────────────────────────────────────────────┘
            │
            │ Gets callbacks from:
            ▼
┌───────────────────────────────────────────────────────────────┐
│  ┌─────────────────┐           ┌─────────────────────────┐    │
│  │ Microtask Queue │           │     Macrotask Queue     │    │
│  │ ─────────────── │           │ ─────────────────────── │    │
│  │ • Promise.then  │           │ • setTimeout            │    │
│  │ • queueMicro... │           │ • setInterval           │    │
│  │ • MutationObs.. │           │ • I/O callbacks         │    │
│  └─────────────────┘           └─────────────────────────┘    │
│                                                                │
│                      ┌─────────────────┐                       │
│                      │    Web APIs     │                       │
│                      │    (Browser)    │                       │
│                      │ • Timer         │                       │
│                      │ • DOM Events    │                       │
│                      │ • fetch         │                       │
│                      └─────────────────┘                       │
└───────────────────────────────────────────────────────────────┘
```

---

## 💡 Pro Tips

1. **Microtasks before macrotasks** - Always remember this!
2. **setTimeout(fn, 0)** doesn't mean "run immediately" - it means "run after current stack and microtasks"
3. **Avoid heavy sync work** - It blocks everything
4. **Use rAF for animations** - Smoother and more efficient
5. **Infinite microtasks freeze the browser** - Be careful with recursive promises

---

## ⚠️ Common Interview Questions

### Q: What's the output?

```javascript
async function async1() {
    console.log('async1 start');
    await async2();
    console.log('async1 end');
}

async function async2() {
    console.log('async2');
}

console.log('script start');
setTimeout(() => console.log('setTimeout'), 0);
async1();
new Promise(resolve => {
    console.log('promise1');
    resolve();
}).then(() => console.log('promise2'));
console.log('script end');
```

<details>
<summary>Answer</summary>

```
script start
async1 start
async2
promise1
script end
async1 end
promise2
setTimeout
```

Note: Code after `await` is like `.then()` - goes to microtask queue!
</details>

---

## 🏆 Checkpoint

Before moving on, make sure you can:
- [ ] Explain the call stack
- [ ] Describe what happens when setTimeout is called
- [ ] Differentiate microtasks from macrotasks
- [ ] Predict execution order in async scenarios
- [ ] Explain why infinite microtasks freeze the browser

---

## 🎉 Module Complete!

Congratulations! You've completed JavaScript Advanced! 🎊

You now understand:
- ✅ Asynchronous programming with Promises and async/await
- ✅ Closures and the scope chain
- ✅ Prototypes and Classes
- ✅ The Event Loop

---

## 📚 What's Next?

Time to add type safety to your JavaScript skills!

**Next up**: [TypeScript Basics](../04-TypeScript-Basics/01-Setup-Config.md)

You're doing amazing! Welcome to TypeScript! 🚀

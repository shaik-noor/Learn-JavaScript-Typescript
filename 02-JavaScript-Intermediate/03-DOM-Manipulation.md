# 🌐 DOM Manipulation

> 💡 **Why This Matters**: The DOM (Document Object Model) is what makes web pages interactive. Every button click, every animation, every dynamic content update - it's all DOM manipulation!

---

## 🎯 Learning Objectives

By the end of this lesson, you will be able to:
- Select elements from the page
- Modify content, attributes, and styles
- Create and remove elements dynamically
- Handle user events (clicks, keyboard input, etc.)
- Understand event delegation

---

## ⏱️ Estimated Time: 60 minutes

---

## 🌳 What is the DOM?

The DOM is a tree representation of your HTML that JavaScript can interact with.

```html
<!DOCTYPE html>
<html>
  <head>
    <title>My Page</title>
  </head>
  <body>
    <h1 id="title">Hello World</h1>
    <p class="content">Welcome!</p>
  </body>
</html>
```

```
       document
          │
        <html>
       /      \
   <head>    <body>
      │       /    \
  <title>   <h1>   <p>
```

---

## 🔍 Selecting Elements

### By ID (Single Element)

```javascript
const title = document.getElementById('title');
console.log(title);  // <h1 id="title">Hello World</h1>
```

### By Query Selector (Modern, Powerful!)

```javascript
// Single element (first match)
const heading = document.querySelector('h1');
const byId = document.querySelector('#title');
const byClass = document.querySelector('.content');
const complex = document.querySelector('div.container > p.first');

// Multiple elements (all matches)
const allParagraphs = document.querySelectorAll('p');
const allButtons = document.querySelectorAll('.btn');

// Returns NodeList - use forEach or convert to array
allParagraphs.forEach(p => console.log(p.textContent));

// Convert to array for more methods
const buttonsArray = [...allButtons];
```

### Other Selection Methods

```javascript
// By class name (returns HTMLCollection)
const items = document.getElementsByClassName('item');

// By tag name
const divs = document.getElementsByTagName('div');

// By name attribute (for forms)
const inputs = document.getElementsByName('email');
```

> 💡 **Best Practice**: Use `querySelector` and `querySelectorAll` - they're the most flexible!

---

## ✏️ Modifying Content

### Text Content

```javascript
const element = document.querySelector('#greeting');

// Get text
console.log(element.textContent);

// Set text (safe - escapes HTML)
element.textContent = 'Hello, World!';

// innerText (similar but respects CSS visibility)
element.innerText = 'Visible text only';
```

### HTML Content

```javascript
// Get HTML
console.log(element.innerHTML);

// Set HTML (⚠️ Be careful with user input - XSS risk!)
element.innerHTML = '<strong>Bold text</strong>';

// Safer: Use textContent for user input
const userInput = '<script>evil()</script>';
element.textContent = userInput;  // Displayed as text, not executed
```

---

## 🎨 Modifying Styles

### Inline Styles

```javascript
const box = document.querySelector('.box');

// Set individual properties (camelCase)
box.style.backgroundColor = 'blue';
box.style.fontSize = '20px';
box.style.padding = '10px';
box.style.borderRadius = '5px';

// Get computed style (all styles including CSS)
const computed = getComputedStyle(box);
console.log(computed.backgroundColor);
```

### CSS Classes (Preferred!)

```javascript
const element = document.querySelector('.card');

// Add class
element.classList.add('active');
element.classList.add('highlight', 'visible');  // Multiple

// Remove class
element.classList.remove('hidden');

// Toggle class (add if missing, remove if present)
element.classList.toggle('selected');

// Check if has class
if (element.classList.contains('active')) {
    console.log('Element is active!');
}

// Replace class
element.classList.replace('old-class', 'new-class');
```

> 💡 **Best Practice**: Use CSS classes instead of inline styles for maintainable code!

---

## 🏷️ Modifying Attributes

```javascript
const link = document.querySelector('a');
const input = document.querySelector('input');

// Get attribute
console.log(link.getAttribute('href'));
console.log(input.getAttribute('type'));

// Set attribute
link.setAttribute('href', 'https://example.com');
link.setAttribute('target', '_blank');

// Remove attribute
input.removeAttribute('disabled');

// Check if has attribute
if (link.hasAttribute('target')) {
    console.log('Link opens in new tab');
}

// Direct property access (for common attributes)
link.href = 'https://newsite.com';
input.value = 'Hello';
input.disabled = true;
input.id = 'myInput';
```

### Data Attributes

Custom attributes that start with `data-`:

```html
<div id="user" data-id="123" data-role="admin" data-full-name="John Doe"></div>
```

```javascript
const user = document.querySelector('#user');

// Access via dataset (camelCase!)
console.log(user.dataset.id);        // "123"
console.log(user.dataset.role);      // "admin"
console.log(user.dataset.fullName);  // "John Doe" (data-full-name)

// Set data attribute
user.dataset.status = 'active';  // Creates data-status="active"
```

---

## ➕ Creating & Removing Elements

### Creating Elements

```javascript
// Create element
const newDiv = document.createElement('div');
newDiv.textContent = 'I am new!';
newDiv.classList.add('card', 'highlight');
newDiv.id = 'new-card';

// Add to page
document.body.appendChild(newDiv);  // At end of body

// More control with insertAdjacentHTML
const container = document.querySelector('.container');
container.insertAdjacentHTML('beforeend', '<p>New paragraph</p>');

// insertAdjacentElement
const newPara = document.createElement('p');
newPara.textContent = 'Another paragraph';
container.insertAdjacentElement('afterbegin', newPara);

/*
 Positions:
 - 'beforebegin': Before the element
 - 'afterbegin': Inside, at the start
 - 'beforeend': Inside, at the end
 - 'afterend': After the element
*/
```

### Removing Elements

```javascript
const toRemove = document.querySelector('#remove-me');

// Modern way
toRemove.remove();

// Old way (still works)
toRemove.parentNode.removeChild(toRemove);
```

### Cloning Elements

```javascript
const original = document.querySelector('.template');

// Clone (true = include children)
const clone = original.cloneNode(true);
clone.id = 'cloned-item';

document.body.appendChild(clone);
```

---

## 👆 Event Handling

Events are actions that happen on the page (clicks, key presses, form submissions, etc.).

### Adding Event Listeners

```javascript
const button = document.querySelector('#myButton');

// Basic click handler
button.addEventListener('click', function() {
    console.log('Button clicked!');
});

// Arrow function
button.addEventListener('click', () => {
    console.log('Clicked with arrow function!');
});

// Named function (easier to remove)
function handleClick() {
    console.log('Handled!');
}
button.addEventListener('click', handleClick);

// Remove listener (must use same function reference!)
button.removeEventListener('click', handleClick);
```

### The Event Object

```javascript
button.addEventListener('click', (event) => {
    console.log(event.type);        // "click"
    console.log(event.target);      // Element that was clicked
    console.log(event.currentTarget); // Element with the listener
    console.log(event.clientX, event.clientY);  // Mouse position
    
    event.preventDefault();  // Prevent default behavior
    event.stopPropagation(); // Stop bubbling to parent elements
});
```

### Common Events

```javascript
// Mouse events
element.addEventListener('click', handler);
element.addEventListener('dblclick', handler);
element.addEventListener('mouseenter', handler);
element.addEventListener('mouseleave', handler);
element.addEventListener('mousemove', handler);

// Keyboard events
document.addEventListener('keydown', (e) => {
    console.log(e.key);        // "Enter", "a", "ArrowUp", etc.
    console.log(e.code);       // "Enter", "KeyA", "ArrowUp", etc.
    console.log(e.ctrlKey);    // true if Ctrl was held
    console.log(e.shiftKey);   // true if Shift was held
});

// Form events
const form = document.querySelector('form');
form.addEventListener('submit', (e) => {
    e.preventDefault();  // Prevent page reload!
    // Handle form data
});

const input = document.querySelector('input');
input.addEventListener('input', (e) => {
    console.log(e.target.value);  // Real-time value
});
input.addEventListener('change', (e) => {
    console.log('Final value:', e.target.value);  // After losing focus
});

// Window events
window.addEventListener('load', () => console.log('Page loaded!'));
window.addEventListener('resize', () => console.log('Window resized!'));
window.addEventListener('scroll', () => console.log('Scrolling!'));
```

---

## 🎯 Event Delegation

Instead of adding listeners to many elements, add ONE to the parent!

```javascript
// ❌ Bad: Adding listener to each button
document.querySelectorAll('.btn').forEach(btn => {
    btn.addEventListener('click', () => { /* ... */ });
});

// ✅ Good: Event delegation
const buttonContainer = document.querySelector('.button-container');

buttonContainer.addEventListener('click', (event) => {
    // Check if clicked element is a button
    if (event.target.classList.contains('btn')) {
        console.log('Button clicked:', event.target.textContent);
        
        // Access data attributes
        const buttonId = event.target.dataset.id;
        console.log('Button ID:', buttonId);
    }
});
```

**Why delegation?**
1. Works for dynamically added elements
2. Better performance (fewer listeners)
3. Easier to manage

---

## 📝 Form Handling

```javascript
const form = document.querySelector('#registrationForm');

form.addEventListener('submit', (event) => {
    event.preventDefault();  // Don't reload page!
    
    // Get form data
    const formData = new FormData(form);
    
    // Access individual fields
    const email = formData.get('email');
    const password = formData.get('password');
    
    // Or get all as object
    const data = Object.fromEntries(formData);
    console.log(data);  // { email: "...", password: "..." }
    
    // Validate
    if (!email || !password) {
        showError('Please fill all fields');
        return;
    }
    
    // Submit data...
    console.log('Submitting:', data);
    
    // Clear form
    form.reset();
});
```

---

## 💡 Pro Tips

1. **Use `querySelector`** - Most flexible selection method
2. **Use event delegation** - For dynamic content and performance
3. **Always `preventDefault()`** on form submit
4. **Use CSS classes** instead of inline styles
5. **Cache DOM references** - Don't query the same element repeatedly

```javascript
// ❌ Bad: Querying every time
for (let i = 0; i < 100; i++) {
    document.querySelector('#counter').textContent = i;
}

// ✅ Good: Cache the reference
const counter = document.querySelector('#counter');
for (let i = 0; i < 100; i++) {
    counter.textContent = i;
}
```

---

## ⚠️ Common Mistakes

### ❌ Selecting elements before they exist
```javascript
// Script in <head> runs before body loads - element is null!
const element = document.querySelector('#myElement');

// Fix 1: Put script at end of body
// Fix 2: Use DOMContentLoaded
document.addEventListener('DOMContentLoaded', () => {
    const element = document.querySelector('#myElement');
});
```

### ❌ Forgetting preventDefault on forms
```javascript
// Form submits and page reloads!
form.addEventListener('submit', (e) => {
    console.log('This log disappears instantly!');
});

// Fix
form.addEventListener('submit', (e) => {
    e.preventDefault();
    console.log('Now it works!');
});
```

---

## ✅ Try It Yourself

### Exercise 1: Click Counter
Create a button that counts clicks:

```javascript
const button = document.querySelector('#clickMe');
const display = document.querySelector('#count');
let count = 0;

button.addEventListener('click', () => {
    // Your code: increment count and update display
});
```

### Exercise 2: Theme Toggle
Toggle between light and dark theme:

```javascript
const toggleBtn = document.querySelector('#themeToggle');
const body = document.body;

toggleBtn.addEventListener('click', () => {
    // Your code: toggle 'dark-theme' class on body
    // Update button text based on current theme
});
```

---

## 🧪 Mini-Project: Interactive Todo List

Build a fully functional todo list!

```html
<div id="app">
    <h1>📝 My Todos</h1>
    <form id="todoForm">
        <input type="text" id="todoInput" placeholder="Add a new todo..." required>
        <button type="submit">Add</button>
    </form>
    <ul id="todoList"></ul>
    <p id="emptyMessage">No todos yet. Add one above!</p>
</div>
```

```javascript
const form = document.querySelector('#todoForm');
const input = document.querySelector('#todoInput');
const list = document.querySelector('#todoList');
const emptyMessage = document.querySelector('#emptyMessage');

let todos = [];

// Add todo
form.addEventListener('submit', (e) => {
    e.preventDefault();
    
    const text = input.value.trim();
    if (!text) return;
    
    const todo = {
        id: Date.now(),
        text,
        completed: false
    };
    
    todos.push(todo);
    renderTodos();
    input.value = '';
    input.focus();
});

// Event Delegation for todo actions
list.addEventListener('click', (e) => {
    const todoItem = e.target.closest('.todo-item');
    if (!todoItem) return;
    
    const todoId = Number(todoItem.dataset.id);
    
    // Toggle complete
    if (e.target.classList.contains('toggle-btn')) {
        todos = todos.map(t => 
            t.id === todoId ? { ...t, completed: !t.completed } : t
        );
        renderTodos();
    }
    
    // Delete
    if (e.target.classList.contains('delete-btn')) {
        todos = todos.filter(t => t.id !== todoId);
        renderTodos();
    }
});

// Render todos
function renderTodos() {
    if (todos.length === 0) {
        list.innerHTML = '';
        emptyMessage.style.display = 'block';
        return;
    }
    
    emptyMessage.style.display = 'none';
    
    list.innerHTML = todos.map(todo => `
        <li class="todo-item ${todo.completed ? 'completed' : ''}" data-id="${todo.id}">
            <span class="todo-text">${todo.text}</span>
            <button class="toggle-btn">${todo.completed ? '↩️' : '✅'}</button>
            <button class="delete-btn">🗑️</button>
        </li>
    `).join('');
}

// Initial render
renderTodos();
```

```css
/* Basic styles */
.todo-item {
    display: flex;
    align-items: center;
    padding: 10px;
    border-bottom: 1px solid #eee;
}

.todo-item.completed .todo-text {
    text-decoration: line-through;
    opacity: 0.5;
}

.todo-text {
    flex: 1;
}

button {
    margin-left: 5px;
    cursor: pointer;
}
```

---

## 🏆 Checkpoint

Before moving on, make sure you can:
- [ ] Select elements with `querySelector` and `querySelectorAll`
- [ ] Modify text content and HTML
- [ ] Add, remove, and toggle CSS classes
- [ ] Create and remove elements dynamically
- [ ] Handle click, keyboard, and form events
- [ ] Use event delegation

---

## 📚 What's Next?

Now let's learn modern JavaScript features that make your code cleaner!

**Next up**: [Modern JavaScript Features](./04-Modern-Features.md)

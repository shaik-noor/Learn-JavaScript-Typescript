# ⏳ Asynchronous JavaScript

> 💡 **Why This Matters**: Real applications fetch data from servers, read files, and perform operations that take time. Understanding async programming is essential for building responsive, modern applications.

---

## 🎯 Learning Objectives

By the end of this lesson, you will be able to:
- Understand the difference between synchronous and asynchronous code
- Use Promises to handle async operations
- Write cleaner async code with `async/await`
- Handle errors in async operations
- Use `Promise.all`, `Promise.race`, and `Promise.allSettled`
- Make API calls with `fetch`

---

## ⏱️ Estimated Time: 60 minutes

---

## 🔄 Sync vs Async

### Synchronous Code (Blocking)

Each line waits for the previous one to finish.

```javascript
console.log("1. Start");
console.log("2. Middle");  // Must wait for "Start"
console.log("3. End");     // Must wait for "Middle"

// Output: 1, 2, 3 (in order)
```

### Asynchronous Code (Non-Blocking)

Some operations run in the background while other code continues.

```javascript
console.log("1. Start");

setTimeout(() => {
    console.log("2. This runs after 2 seconds");
}, 2000);

console.log("3. End");

// Output: 1, 3, then 2 (after 2 seconds)
```

**Why async?** 
- Fetching data from a server might take 1-3 seconds
- You don't want to freeze the entire UI while waiting
- Async lets the app stay responsive

---

## 📞 Callbacks (The Old Way)

A callback is a function passed to another function to run after something finishes.

```javascript
function fetchUser(userId, callback) {
    setTimeout(() => {
        const user = { id: userId, name: "Alice" };
        callback(user);
    }, 1000);
}

fetchUser(1, (user) => {
    console.log("User:", user);
});
```

### 😱 Callback Hell

Nested callbacks become unreadable fast!

```javascript
// Get user → Get posts → Get comments → Get likes
getUser(userId, (user) => {
    getPosts(user.id, (posts) => {
        getComments(posts[0].id, (comments) => {
            getLikes(comments[0].id, (likes) => {
                console.log("Finally got likes:", likes);
                // 😵 This is CALLBACK HELL!
            });
        });
    });
});
```

---

## 🤝 Promises (The Better Way)

A Promise represents a value that may be available now, later, or never.

### Promise States

```
       ┌─────────────┐
       │   PENDING   │
       │  (waiting)  │
       └──────┬──────┘
              │
       ┌──────┴──────┐
       ▼             ▼
   FULFILLED      REJECTED
   (success)      (failure)
```

### Creating a Promise

```javascript
const fetchData = new Promise((resolve, reject) => {
    // Simulating async operation
    setTimeout(() => {
        const success = true;
        
        if (success) {
            resolve({ data: "Here's my data!" });  // ✅ Success
        } else {
            reject(new Error("Something went wrong"));  // ❌ Failure
        }
    }, 1000);
});
```

### Consuming a Promise

```javascript
fetchData
    .then(result => {
        console.log("Success:", result);
    })
    .catch(error => {
        console.error("Error:", error.message);
    })
    .finally(() => {
        console.log("Always runs, success or fail");
    });
```

### Chaining Promises ⭐

```javascript
fetchUser(1)
    .then(user => {
        console.log("Got user:", user.name);
        return fetchPosts(user.id);  // Return next Promise
    })
    .then(posts => {
        console.log("Got posts:", posts.length);
        return fetchComments(posts[0].id);
    })
    .then(comments => {
        console.log("Got comments:", comments);
    })
    .catch(error => {
        console.error("Error anywhere in chain:", error);
    });
```

Much cleaner than callback hell! 🎉

---

## ⚡ Async/Await (The Modern Way)

Makes async code look and behave like sync code!

```javascript
// async function returns a Promise
async function getData() {
    try {
        const user = await fetchUser(1);        // Wait for it
        console.log("Got user:", user.name);
        
        const posts = await fetchPosts(user.id);  // Wait for it
        console.log("Got posts:", posts.length);
        
        const comments = await fetchComments(posts[0].id);
        console.log("Got comments:", comments);
        
        return comments;  // Wrapped in Promise automatically
    } catch (error) {
        console.error("Error:", error);
        throw error;  // Re-throw if needed
    }
}

// Call the async function
getData()
    .then(result => console.log("Final result:", result))
    .catch(error => console.error("Caught:", error));
```

### Key Rules

1. `await` can only be used inside `async` functions
2. `async` functions always return a Promise
3. Use `try/catch` for error handling

---

## 🌐 Fetching Data with `fetch`

The `fetch` API is the modern way to make HTTP requests.

### Basic GET Request

```javascript
async function getUsers() {
    try {
        const response = await fetch('https://jsonplaceholder.typicode.com/users');
        
        // Check if request was successful
        if (!response.ok) {
            throw new Error(`HTTP error! Status: ${response.status}`);
        }
        
        const users = await response.json();  // Parse JSON body
        console.log(users);
        return users;
    } catch (error) {
        console.error("Failed to fetch:", error);
    }
}

getUsers();
```

### POST Request

```javascript
async function createUser(userData) {
    try {
        const response = await fetch('https://api.example.com/users', {
            method: 'POST',
            headers: {
                'Content-Type': 'application/json',
            },
            body: JSON.stringify(userData)
        });
        
        if (!response.ok) {
            throw new Error(`HTTP error! Status: ${response.status}`);
        }
        
        const newUser = await response.json();
        console.log("Created user:", newUser);
        return newUser;
    } catch (error) {
        console.error("Failed to create user:", error);
    }
}

createUser({ name: "Alice", email: "alice@mail.com" });
```

### Other HTTP Methods

```javascript
// PUT (update)
await fetch(url, {
    method: 'PUT',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(updateData)
});

// DELETE
await fetch(url, {
    method: 'DELETE'
});

// With authentication
await fetch(url, {
    headers: {
        'Authorization': `Bearer ${token}`
    }
});
```

---

## 🚀 Promise Helper Methods

### `Promise.all` - Wait for ALL Promises

Runs promises in parallel, fails fast if any reject.

```javascript
async function getAllData() {
    try {
        const [users, posts, comments] = await Promise.all([
            fetch('api/users').then(r => r.json()),
            fetch('api/posts').then(r => r.json()),
            fetch('api/comments').then(r => r.json())
        ]);
        
        console.log("All data loaded!", { users, posts, comments });
    } catch (error) {
        console.error("One request failed:", error);
    }
}

// ⚡ Runs in parallel - much faster than sequential!
```

### `Promise.race` - First One Wins

Returns as soon as ANY promise settles (resolves or rejects).

```javascript
// Timeout pattern
const fetchWithTimeout = Promise.race([
    fetch('api/slow-endpoint'),
    new Promise((_, reject) => 
        setTimeout(() => reject(new Error('Timeout!')), 5000)
    )
]);
```

### `Promise.allSettled` - Wait for ALL (No Fail Fast)

Waits for all promises, returns status of each.

```javascript
const results = await Promise.allSettled([
    fetch('api/users'),
    fetch('api/might-fail'),
    fetch('api/posts')
]);

results.forEach((result, index) => {
    if (result.status === 'fulfilled') {
        console.log(`Request ${index} succeeded:`, result.value);
    } else {
        console.log(`Request ${index} failed:`, result.reason);
    }
});
```

### `Promise.any` - First Successful One

Returns first successful promise, ignores rejections.

```javascript
// Try multiple sources, use first one that works
const data = await Promise.any([
    fetch('primary-api.com/data'),
    fetch('backup-api.com/data'),
    fetch('fallback-api.com/data')
]);
```

---

## ⚠️ Error Handling Patterns

### Try/Catch (Recommended)

```javascript
async function fetchData() {
    try {
        const response = await fetch(url);
        if (!response.ok) throw new Error(`Status: ${response.status}`);
        return await response.json();
    } catch (error) {
        if (error.name === 'AbortError') {
            console.log('Request was cancelled');
        } else if (error.message.includes('Status')) {
            console.log('Server error:', error.message);
        } else {
            console.log('Network error:', error.message);
        }
        throw error;  // Re-throw for caller to handle
    }
}
```

### Wrapper Function

```javascript
async function safeAsync(promise) {
    try {
        const result = await promise;
        return [result, null];
    } catch (error) {
        return [null, error];
    }
}

// Usage
const [data, error] = await safeAsync(fetch(url).then(r => r.json()));

if (error) {
    console.log('Failed:', error);
} else {
    console.log('Success:', data);
}
```

---

## ⏰ Async Timing Functions

### Delay/Sleep Function

```javascript
const delay = (ms) => new Promise(resolve => setTimeout(resolve, ms));

async function demo() {
    console.log("Starting...");
    await delay(2000);
    console.log("2 seconds later...");
}
```

### Retry Pattern

```javascript
async function fetchWithRetry(url, retries = 3, delay = 1000) {
    for (let i = 0; i < retries; i++) {
        try {
            return await fetch(url).then(r => r.json());
        } catch (error) {
            console.log(`Attempt ${i + 1} failed, retrying...`);
            if (i < retries - 1) {
                await new Promise(r => setTimeout(r, delay));
            }
        }
    }
    throw new Error(`Failed after ${retries} attempts`);
}
```

---

## 💡 Pro Tips

1. **Always handle errors** - Unhandled promise rejections can crash apps
2. **Use `Promise.all`** when requests are independent
3. **Check `response.ok`** - `fetch` doesn't throw on HTTP errors
4. **Avoid mixing** callbacks and promises
5. **Use async/await** for cleaner code, but understand promises first

---

## ⚠️ Common Mistakes

### ❌ Forgetting `await`
```javascript
// Wrong - data is a Promise, not the actual data!
const data = fetch(url).then(r => r.json());
console.log(data);  // Promise {<pending>}

// Correct
const data = await fetch(url).then(r => r.json());
console.log(data);  // Actual data
```

### ❌ Sequential When Parallel is Better
```javascript
// Slow - one after another
const users = await fetch('/users').then(r => r.json());
const posts = await fetch('/posts').then(r => r.json());
// Total time: user time + posts time

// Fast - parallel
const [users, posts] = await Promise.all([
    fetch('/users').then(r => r.json()),
    fetch('/posts').then(r => r.json())
]);
// Total time: max(user time, posts time)
```

### ❌ Not Handling Fetch Errors Properly
```javascript
// Wrong - fetch doesn't throw on 404 or 500!
const data = await fetch('/api/data').then(r => r.json());

// Correct
const response = await fetch('/api/data');
if (!response.ok) throw new Error('Request failed');
const data = await response.json();
```

---

## ✅ Try It Yourself

### Exercise 1: Sequential to Parallel
Convert this sequential code to parallel:

```javascript
// Current (slow)
async function loadDashboard() {
    const user = await fetchUser();
    const posts = await fetchPosts();
    const notifications = await fetchNotifications();
    
    return { user, posts, notifications };
}

// Your solution (fast):
async function loadDashboardFast() {
    // Use Promise.all
}
```

### Exercise 2: Fetch with Error Handling
Create a robust fetch function:

```javascript
async function fetchJSON(url) {
    // 1. Fetch the URL
    // 2. Check if response.ok
    // 3. Parse JSON
    // 4. Handle errors appropriately
    // 5. Return data or throw meaningful error
}
```

---

## 🧪 Mini-Project: Weather App

Build a simple weather fetcher:

```javascript
const API_KEY = 'your-api-key';  // Sign up at openweathermap.org
const BASE_URL = 'https://api.openweathermap.org/data/2.5';

async function getWeather(city) {
    try {
        const url = `${BASE_URL}/weather?q=${city}&appid=${API_KEY}&units=metric`;
        const response = await fetch(url);
        
        if (!response.ok) {
            if (response.status === 404) {
                throw new Error(`City "${city}" not found`);
            }
            throw new Error(`Weather API error: ${response.status}`);
        }
        
        const data = await response.json();
        
        return {
            city: data.name,
            country: data.sys.country,
            temp: Math.round(data.main.temp),
            description: data.weather[0].description,
            humidity: data.main.humidity,
            windSpeed: data.wind.speed
        };
    } catch (error) {
        console.error("Failed to get weather:", error.message);
        throw error;
    }
}

async function getWeatherForMultipleCities(cities) {
    const results = await Promise.allSettled(
        cities.map(city => getWeather(city))
    );
    
    return results.map((result, index) => ({
        city: cities[index],
        success: result.status === 'fulfilled',
        data: result.status === 'fulfilled' ? result.value : null,
        error: result.status === 'rejected' ? result.reason.message : null
    }));
}

// Usage
async function main() {
    console.log("🌤️ Weather Report\n");
    
    const weather = await getWeather("London");
    console.log(`${weather.city}, ${weather.country}: ${weather.temp}°C`);
    console.log(`Conditions: ${weather.description}`);
    
    console.log("\n📍 Multiple Cities:\n");
    
    const cities = ["Tokyo", "Paris", "InvalidCity", "Sydney"];
    const results = await getWeatherForMultipleCities(cities);
    
    results.forEach(r => {
        if (r.success) {
            console.log(`✅ ${r.data.city}: ${r.data.temp}°C`);
        } else {
            console.log(`❌ ${r.city}: ${r.error}`);
        }
    });
}

main();
```

---

## 🏆 Checkpoint

Before moving on, make sure you can:
- [ ] Explain the difference between sync and async
- [ ] Create and consume Promises
- [ ] Use `async/await` syntax
- [ ] Handle errors with try/catch
- [ ] Use `fetch` for API calls
- [ ] Apply `Promise.all` for parallel operations
- [ ] Handle HTTP errors properly

---

## 📚 What's Next?

Now let's understand one of JavaScript's most powerful (and tricky) concepts!

**Next up**: [Closures & Scope](./02-Closures-and-Scope.md)

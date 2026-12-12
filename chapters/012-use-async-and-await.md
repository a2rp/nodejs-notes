# Chapter 012 - Use Async and Await

| Previous: [Chapter 011 - ](./011-use-promises.md) | [Course home](../README.md) | Next: [Chapter 013 - Handle Node.js Errors](./013-handle-errors.md) |

**Section:** Asynchronous JavaScript  
**Prerequisites:** Chapters 010-011  
**Core idea:** Async functions return promises. Await pauses that function until a promise settles while allowing the event loop to run other work.

## Await a result

~~~js
const fs = require("node:fs/promises");

async function readMessage() {
  const text = await fs.readFile("message.txt", "utf8");
  return text.trim();
}

readMessage().then(console.log);
~~~

An async function always returns a Promise, even when it returns an ordinary value.

## Handle failures with try and catch

~~~js
async function readConfig() {
  try {
    const text = await fs.readFile("config.json", "utf8");
    return JSON.parse(text);
  } catch (error) {
    console.error("Configuration failed:", error.message);
    throw error;
  }
}
~~~

Throwing again preserves the failure for the caller. Alternatively, return a deliberate fallback only when the application can safely continue.

## Run independent tasks concurrently

~~~js
const [profile, settings] = await Promise.all([
  loadProfile(),
  loadSettings()
]);
~~~

Do not await independent operations one after another unless order matters.

## Quick questions with solved answers

1. **What does an async function return?** A Promise.
2. **How do you handle a rejected awaited promise?** Use try/catch or let it reject to a caller that handles it.
3. **How do you await independent tasks concurrently?** Pass their promises to Promise.all.

## Exercises with solved answers

### Exercise 1: Return a computed value from an async function

**Solution:**

~~~js
async function getDouble(value) {
  return value * 2;
}
~~~

The call returns a Promise that fulfills with the doubled value.

### Exercise 2: Read a JSON file with a failure handler

**Solution:**

~~~js
async function loadJson(filename) {
  try {
    const text = await fs.readFile(filename, "utf8");
    return JSON.parse(text);
  } catch (error) {
    console.error(error.message);
    throw error;
  }
}
~~~

## Coding challenge: Load a dashboard safely

Load two independent resources concurrently, return a named result, and report failures.

**Solved solution:**

~~~js
async function loadDashboard() {
  try {
    const [profile, alerts] = await Promise.all([
      loadProfile(),
      loadAlerts()
    ]);
    return { profile, alerts };
  } catch (error) {
    console.error("Dashboard unavailable:", error.message);
    throw error;
  }
}
~~~

## Common mistakes

- Forgetting that async functions return promises.
- Awaiting independent requests sequentially and making the total wait longer.
- Catching an error and silently continuing with invalid data.
- Using await at top level in a file type that does not support it.

## Key takeaways

- Await makes asynchronous control flow easier to read.
- Use try/catch for local error handling and propagate failures deliberately.
- Use Promise.all when operations are independent and all must succeed.

| Previous: [Chapter 011 - ](./011-use-promises.md) | [Course home](../README.md) | Next: [Chapter 013 - Handle Node.js Errors](./013-handle-errors.md) |


## References

- [async function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/async_function)

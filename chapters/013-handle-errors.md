# Chapter 013 - Handle Errors

| Previous: [Chapter 012 - Use Async and Await](./012-use-async-and-await.md) | [Course home](../README.md) | Next: [Chapter 014 - Organize CommonJS Modules](./014-organize-commonjs-modules.md) |

**Section:** Reliability  
**Core idea:** Errors describe failed operations. Handle them where you can recover, add useful context, or translate them into a safe response.

## Catch synchronous errors

~~~js
try {
  const value = JSON.parse('{"active": true}');
  console.log(value.active);
} catch (error) {
  console.error("Invalid data:", error.message);
}
~~~

Use try/catch around code that can throw. Do not silently discard failures.

## Handle promise failures

~~~js
async function loadConfig() {
  try {
    const fs = require("node:fs/promises");
    const raw = await fs.readFile("config.json", "utf8");
    return JSON.parse(raw);
  } catch (error) {
    if (error.code === "ENOENT") {
      throw new Error("Create config.json before starting the app");
    }
    throw error;
  }
}
~~~

Add context when it helps a caller decide what to do. Preserve the original failure when useful with the Error cause option.

## Make failures actionable

A useful error says what operation failed and gives a safe next step. Avoid returning file paths, secrets, query details, or stack traces to untrusted clients.

~~~js
function requirePositiveInteger(value) {
  const number = Number(value);
  if (!Number.isInteger(number) || number <= 0) {
    throw new TypeError("Expected a positive whole number");
  }
  return number;
}
~~~

Validate input early so invalid data does not travel through the program.

## Solved questions

1. **Should every error be caught immediately?** No. Catch it where you can recover or convert it; otherwise let it reach a suitable boundary.
2. **What is an unhandled rejection?** A rejected promise without a rejection handler.
3. **Should client responses contain stack traces?** No. Keep diagnostic detail private and return a safe message.

## Exercises with solutions

### Exercise 1: Validate a port

~~~js
function parsePort(raw) {
  const port = Number(raw);
  if (!Number.isInteger(port) || port < 1 || port > 65535) {
    throw new RangeError("Port must be an integer from 1 to 65535");
  }
  return port;
}
~~~

### Exercise 2: Handle an async failure

**Solution:** Await the operation inside try/catch and log a concise message. Return a fallback only when continuing is valid.

## Coding challenge: Safe JSON parser

~~~js
function parseJson(text) {
  try {
    return JSON.parse(text);
  } catch (cause) {
    throw new Error("Input must be valid JSON", { cause });
  }
}
~~~

## Common mistakes

- Catching and ignoring an error.
- Exposing internal diagnostics to clients.
- Using a broad catch to hide a programming bug.

## Key takeaways

- Validate at boundaries and handle errors at useful boundaries.
- Include actionable context while preserving diagnostic causes.
- Separate private logs from public responses.

| Previous: [Chapter 012 - Use Async and Await](./012-use-async-and-await.md) | [Course home](../README.md) | Next: [Chapter 014 - Organize CommonJS Modules](./014-organize-commonjs-modules.md) |


## References

- [Errors in Node.js](https://nodejs.org/api/errors.html)

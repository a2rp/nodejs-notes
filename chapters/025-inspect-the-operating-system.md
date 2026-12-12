# Chapter 025 - Inspect the Operating System

| Previous: [Chapter 024 - Build Safe File Paths](./024-build-safe-file-paths.md) | [Course home](../README.md) | Next: [Chapter 026 - Parse and Build URLs](./026-parse-and-build-urls.md) |

**Section:** Core modules  
**Prerequisites:** JavaScript functions, objects, and basic error handling  
**Core idea:** The OS module reports details about the current machine and runtime environment.

## How it works

Use these values for diagnostics or optional tuning, not as assumptions that make an app work on only one developer's computer. Prefer environment configuration for deploy-specific choices. Avoid printing machine details publicly when they could reveal sensitive infrastructure information.

## Example: use the built-in API

~~~js
const os = require("node:os");

console.log("Platform:", os.platform());
console.log("Architecture:", os.arch());
console.log("CPU count:", os.cpus().length);
console.log("Free memory:", os.freemem());
console.log("Home folder:", os.homedir());
~~~

Keep the operation in a function so it can be reused and tested. Check the official behavior of each option in the runtime documentation available with your installed version; do not guess at edge cases.

## Another practical pattern

A useful second step is to validate input, perform one focused operation, and return a plain value. Let the caller decide whether to print, store, or send that result. This makes code easier to reuse and test.

## Solved questions

1. **What does this module help a program do?** The OS module reports details about the current machine and runtime environment.
2. **What is a good reason to wrap the operation in a function?** It makes behavior reusable, easier to test, and easier to give clear inputs and outputs.
3. **What should happen when the operation fails?** The error should reach a caller that can respond appropriately; do not hide it.

## Exercises with solved answers

### Exercise 1

Show the available memory in megabytes.

**Solution:** Use Math.round(os.freemem() / 1024 / 1024) and label the result MB.

### Exercise 2

Name one edge case to test.

**Solution:** Test empty or malformed input, an unavailable resource, or a listener/consumer failure, depending on the operation.

## Coding challenge: Build a small utility

Write a small diagnostic function that returns platform, architecture, CPU count, and free memory as an object.

**Solved solution:** Create a function returning selected os values. Keep collection separate from printing so tests can inspect the object.

## Common mistakes

- Assuming a machine, input, or event is always available.
- Ignoring failure and cleanup paths.
- Building unbounded work that can consume too much memory.

## Key takeaways

- Use built-in modules for focused, well-defined tasks.
- Validate inputs and handle failures explicitly.
- Prefer reusable functions and test normal and edge cases.

| Previous: [Chapter 024 - Build Safe File Paths](./024-build-safe-file-paths.md) | [Course home](../README.md) | Next: [Chapter 026 - Parse and Build URLs](./026-parse-and-build-urls.md) |


## References

- [OS API](https://nodejs.org/api/os.html)

# Chapter 024 - Build Safe File Paths

| Previous: [Chapter 023 - Work with Files](./023-work-with-files.md) | [Course home](../README.md) | Next: [Chapter 025 - Inspect the Operating System](./025-inspect-the-operating-system.md) |

**Section:** Core modules  
**Prerequisites:** Node.js basics and JavaScript functions  
**Core idea:** The path module builds and analyzes paths using the current operating systemâ€™s conventions.

## How it works

Use join for readable path construction and resolve when an absolute path is needed. Avoid hard-coded separators. When mapping user-supplied names into a directory, normalize and validate them so they cannot escape the intended root.

## Example: a minimal working pattern

~~~js
const path = require("node:path");

const dataDir = path.join(__dirname, "data");
const file = path.resolve(dataDir, "notes.json");

console.log(path.basename(file));
console.log(path.extname(file));
console.log(path.dirname(file));
~~~

This example shows the smallest useful shape. Add validation, explicit error handling, and predictable cleanup before using the same idea in a larger application.

## A second practical example

Use the same API around a realistic task: isolate the operation in a named function, keep configuration separate from user data, and return a clear result to the caller. Avoid synchronous operations in request paths when they can stall unrelated work.

## Solved questions

1. **What does this API help a Node program do?** The path module builds and analyzes paths using the current operating systemâ€™s conventions.
2. **What should you consider before using it with user-controlled input?** Validate input and restrict it to the intended resource or operation.
3. **How should failure be handled?** Check expected cases explicitly and report unexpected errors with useful private diagnostic detail.

## Exercises with solved answers

### Exercise 1

Build an absolute path to data/users.json relative to the current script.

**Solution:** Use path.resolve(__dirname, 'data', 'users.json').

### Exercise 2

Name one failure case worth testing.

**Solution:** Test missing, malformed, or unauthorized input as appropriate, and confirm the program returns a predictable result without leaking sensitive details.

## Coding challenge: Apply the API safely

Write a helper that accepts a simple filename and rejects directory traversal.

**Solved solution:** Resolve the allowed root and candidate path, then inspect path.relative. Reject absolute input and any relative result that starts outside the root.

## Common mistakes

- Using a synchronous API in a latency-sensitive request handler.
- Trusting input without validation.
- Ignoring error paths or leaving resources open.

## Key takeaways

- Understand what the API returns and how it reports failures.
- Validate input at boundaries and use safe defaults.
- Test normal, missing, and invalid cases.

| Previous: [Chapter 023 - Work with Files](./023-work-with-files.md) | [Course home](../README.md) | Next: [Chapter 025 - Inspect the Operating System](./025-inspect-the-operating-system.md) |


## References

- [Path API](https://nodejs.org/api/path.html)

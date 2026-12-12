# Chapter 023 - Work with Files

| Previous: [Chapter 022 - Secure Traffic with HTTPS](./022-secure-traffic-with-https.md) | [Course home](../README.md) | Next: [Chapter 024 - Build Safe File Paths](./024-build-safe-file-paths.md) |

**Section:** Core modules  
**Prerequisites:** Node.js basics and JavaScript functions  
**Core idea:** The filesystem module reads, writes, inspects, and manages files and directories.

## How it works

Prefer promise-based or callback APIs in servers so filesystem work does not block the JavaScript thread. Choose write flags deliberately: wx creates a new file and fails if it already exists. Validate paths when user input affects them.

## Example: a minimal working pattern

~~~js
const fs = require("node:fs/promises");

async function saveNote(file, text) {
  await fs.writeFile(file, text, { encoding: "utf8", flag: "wx" });
}

saveNote("./note.txt", "Review promises")
  .then(() => console.log("Created"))
  .catch(error => console.error(error.code, error.message));
~~~

This example shows the smallest useful shape. Add validation, explicit error handling, and predictable cleanup before using the same idea in a larger application.

## A second practical example

Use the same API around a realistic task: isolate the operation in a named function, keep configuration separate from user data, and return a clear result to the caller. Avoid synchronous operations in request paths when they can stall unrelated work.

## Solved questions

1. **What does this API help a Node program do?** The filesystem module reads, writes, inspects, and manages files and directories.
2. **What should you consider before using it with user-controlled input?** Validate input and restrict it to the intended resource or operation.
3. **How should failure be handled?** Check expected cases explicitly and report unexpected errors with useful private diagnostic detail.

## Exercises with solved answers

### Exercise 1

Read a UTF-8 file and handle the missing-file case.

**Solution:** Use fs.readFile(path, "utf8") in try/catch and check error.code for ENOENT before reporting a friendly message.

### Exercise 2

Name one failure case worth testing.

**Solution:** Test missing, malformed, or unauthorized input as appropriate, and confirm the program returns a predictable result without leaking sensitive details.

## Coding challenge: Apply the API safely

Create a notes utility that creates a file only if it does not exist, then reads its contents.

**Solved solution:** Use fs.writeFile with flag wx, handle EEXIST as already existing, then call fs.readFile with utf8 and print the result. Report other errors.

## Common mistakes

- Using a synchronous API in a latency-sensitive request handler.
- Trusting input without validation.
- Ignoring error paths or leaving resources open.

## Key takeaways

- Understand what the API returns and how it reports failures.
- Validate input at boundaries and use safe defaults.
- Test normal, missing, and invalid cases.

| Previous: [Chapter 022 - Secure Traffic with HTTPS](./022-secure-traffic-with-https.md) | [Course home](../README.md) | Next: [Chapter 024 - Build Safe File Paths](./024-build-safe-file-paths.md) |


## References

- [File system API](https://nodejs.org/api/fs.html)

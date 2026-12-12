# Chapter 034 - Use the util Module

| Previous: [Chapter 033 - Check Program Assumptions](./033-check-program-assumptions.md) | [Course home](../README.md) | Next: [Chapter 035 - Build Command Line Prompts](./035-build-command-line-prompts.md) |

**Section:** Core modules  
**Prerequisites:** JavaScript fundamentals  
**Core idea:** The util module provides helpers for debugging, inspection, formatting, and compatibility tasks.

## How it works

Use inspect to view nested objects while debugging and format for controlled diagnostic output. Prefer clear application-specific messages for users. Avoid logging secrets, session tokens, or personal information.

## Example

~~~js
const util = require("node:util");

const inspect = util.inspect(
  { user: { name: "Ari" }, active: true },
  { depth: 4, colors: process.stdout.isTTY }
);

console.log(inspect);
console.log(util.format("Loaded %d records", 3));
~~~

The example is intentionally small. Place reusable behavior in a function and separate input collection from computation. This makes the code easier to test and change.

## Another practical example

In a real command-line or service program, validate the input, use the feature for one clear purpose, and return or display a result that the caller can understand. Add a test for the normal case and a boundary case.

## Solved questions

1. **What problem does this topic address?** The util module provides helpers for debugging, inspection, formatting, and compatibility tasks.
2. **What should you do with invalid input?** Validate it and return a deliberate message or error.
3. **How can you keep this code maintainable?** Use clear names, small functions, and tests for expected behavior.

## Exercises with solved answers

### Exercise 1

Format a message containing an item count.

**Solution:** Use util.format("Loaded %d items", count), or a template string for simple formatting.

### Exercise 2

Give one boundary case to test.

**Solution:** Test empty input, a missing value, an unexpected type, or cancellation, depending on the task.

## Coding challenge: Build a small utility

Create a diagnostic helper that prints an object while redacting a password field.

**Solved solution:** Copy the object into a safe representation, replace password with a redaction marker, and inspect that safe copy. Do not mutate the original object.

## Common mistakes

- Treating untrusted input as already valid.
- Forgetting cleanup when a resource or prompt is opened.
- Using clever syntax that makes control flow harder to understand.

## Key takeaways

- Use the feature for a specific, clear purpose.
- Validate boundaries and handle errors intentionally.
- Keep examples testable and readable.

| Previous: [Chapter 033 - Check Program Assumptions](./033-check-program-assumptions.md) | [Course home](../README.md) | Next: [Chapter 035 - Build Command Line Prompts](./035-build-command-line-prompts.md) |


## References

- [Utilities API](https://nodejs.org/api/util.html)

# Chapter 033 - Check Program Assumptions

| Previous: [Chapter 032 - Resolve Network Names with DNS](./032-resolve-network-names-with-dns.md) | [Course home](../README.md) | Next: [Chapter 034 - Build Command Line Prompts](./034-use-the-util-module.md) |

**Section:** Core modules  
**Prerequisites:** JavaScript fundamentals  
**Core idea:** Assertions express conditions that must be true during development or in internal program logic.

## How it works

Assertions are useful for tests and internal invariants, not for validating ordinary user input. User mistakes should produce deliberate validation messages rather than assertion failures. Strict assertions avoid surprising coercion.

## Example

~~~js
const assert = require("node:assert/strict");

function total(items) {
  assert.ok(Array.isArray(items), "items must be an array");
  return items.reduce((sum, value) => sum + value, 0);
}

assert.equal(total([2, 3]), 5);
~~~

The example is intentionally small. Place reusable behavior in a function and separate input collection from computation. This makes the code easier to test and change.

## Another practical example

In a real command-line or service program, validate the input, use the feature for one clear purpose, and return or display a result that the caller can understand. Add a test for the normal case and a boundary case.

## Solved questions

1. **What problem does this topic address?** Assertions express conditions that must be true during development or in internal program logic.
2. **What should you do with invalid input?** Validate it and return a deliberate message or error.
3. **How can you keep this code maintainable?** Use clear names, small functions, and tests for expected behavior.

## Exercises with solved answers

### Exercise 1

Assert that a function returns exactly the expected value.

**Solution:** Use assert.equal(actual, expected) from node:assert/strict.

### Exercise 2

Give one boundary case to test.

**Solution:** Test empty input, a missing value, an unexpected type, or cancellation, depending on the task.

## Coding challenge: Build a small utility

Write a tested helper that calculates the average of a non-empty array.

**Solved solution:** Validate the input with explicit errors, calculate sum divided by length, and assert results for normal values, decimals, and an empty array.

## Common mistakes

- Treating untrusted input as already valid.
- Forgetting cleanup when a resource or prompt is opened.
- Using clever syntax that makes control flow harder to understand.

## Key takeaways

- Use the feature for a specific, clear purpose.
- Validate boundaries and handle errors intentionally.
- Keep examples testable and readable.

| Previous: [Chapter 032 - Resolve Network Names with DNS](./032-resolve-network-names-with-dns.md) | [Course home](../README.md) | Next: [Chapter 034 - Build Command Line Prompts](./034-use-the-util-module.md) |


## References

- [Assert API](https://nodejs.org/api/assert.html)

# Chapter 108 - Navigate the Built-In Module Reference

| Previous: [Chapter 107 - Review with a Node.js Exam](./107-review-with-a-nodejs-exam.md) | [Course home](../README.md) | Next: [Chapter 109 - Use EventEmitter Correctly](./109-use-eventemitter-correctly.md) |

**Section:** Reference guide  
**Prerequisites:** Node.js fundamentals and asynchronous programming  
**Core idea:** Built-in modules provide documented APIs for common runtime, filesystem, networking, process, and test tasks.

## What to remember

Choose a module by the job it performs, check the exact API available in the installed Node version, and read deprecation notices. Prefer the node: prefix for built-ins. Build small experiments to confirm callback, promise, stream, and error behavior.

## Example

~~~js
const modules = [
  "node:fs/promises",
  "node:path",
  "node:http",
  "node:events",
  "node:crypto",
  "node:test"
];

for (const name of modules) {
  console.log(name);
}
~~~

Before using any API, confirm its behavior and availability in the Node version used by the project. Prefer the smallest API that meets the requirement and test its error and cleanup behavior.

## A second practical pattern

Write a tiny example in isolation, then add it to a project behind a clear function. Include one success case, one failure case, and one cleanup or boundary case.

## Solved questions

1. **What should this chapter help you understand?** Built-in modules provide documented APIs for common runtime, filesystem, networking, process, and test tasks.
2. **How should you confirm runtime behavior?** Check the installed version's built-in API documentation and run a focused local experiment.
3. **What should a test include?** Expected output, an invalid or failing case, and cleanup where resources are involved.

## Exercises with solved answers

### Exercise 1

Why prefix a built-in import with node:?

**Solution:** It clearly identifies a Node built-in and avoids ambiguity with an installed package of a similar name.

### Exercise 2

Name one common misuse.

**Solution:** Relying on assumed behavior without checking version, errors, ordering, or resource cleanup.

## Coding challenge: Demonstrate the API

Choose built-ins for reading JSON, building paths, and writing tests.

**Solved solution:** Use node:fs/promises for file operations, node:path for portable paths, and node:test with node:assert/strict for automated tests. Handle filesystem errors explicitly.

## Common mistakes

- Guessing API details from memory.
- Ignoring deprecations or supported-version differences.
- Forgetting listener, worker, or resource cleanup.

## Key takeaways

- Verify the exact API for the runtime you use.
- Build a small example before adopting a pattern.
- Include solved practice and failure cases in your review.

| Previous: [Chapter 107 - Review with a Node.js Exam](./107-review-with-a-nodejs-exam.md) | [Course home](../README.md) | Next: [Chapter 109 - Use EventEmitter Correctly](./109-use-eventemitter-correctly.md) |


## References

- [Node.js API documentation](https://nodejs.org/api/)

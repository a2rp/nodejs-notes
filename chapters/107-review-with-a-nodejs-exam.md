# Chapter 107 - Review with a Node.js Exam

| Previous: [Chapter 106 - Choose Raspberry Pi Components](./106-choose-raspberry-pi-components.md) | [Course home](../README.md) | Next: [Chapter 108 - Navigate the Built-In Module Reference](./108-navigate-the-built-in-module-reference.md) |

**Section:** Review and reference  
**Prerequisites:** Node.js fundamentals and asynchronous programming  
**Core idea:** A good review checks whether you can explain, predict, build, and debug Node.js behavior.

## What to remember

Review fundamentals through active recall: explain the event loop, write a promise chain, build a route, use parameterized SQL, test a function, and describe a secure shutdown. A quiz score is useful only when missed concepts lead to practice.

## Example

~~~js
// Predict before running:
console.log("A");
setTimeout(() => console.log("C"), 0);
Promise.resolve().then(() => console.log("B"));
console.log("D");
// Answer: A, D, B, C
~~~

Before using any API, confirm its behavior and availability in the Node version used by the project. Prefer the smallest API that meets the requirement and test its error and cleanup behavior.

## A second practical pattern

Write a tiny example in isolation, then add it to a project behind a clear function. Include one success case, one failure case, and one cleanup or boundary case.

## Solved questions

1. **What should this chapter help you understand?** A good review checks whether you can explain, predict, build, and debug Node.js behavior.
2. **How should you confirm runtime behavior?** Check the installed version's built-in API documentation and run a focused local experiment.
3. **What should a test include?** Expected output, an invalid or failing case, and cleanup where resources are involved.

## Exercises with solved answers

### Exercise 1

What is the output order in the code example?

**Solution:** A, D, B, C: synchronous logs first, promise reaction next, timer afterward.

### Exercise 2

Name one common misuse.

**Solution:** Relying on assumed behavior without checking version, errors, ordering, or resource cleanup.

## Coding challenge: Demonstrate the API

Take a 30-minute closed-notes check: build and test one JSON endpoint.

**Solved solution:** Create a route, validate input, return correct success and error statuses, add unit or integration tests, handle async errors, and explain how secrets are configured. Review any missed part and repeat.

## Common mistakes

- Guessing API details from memory.
- Ignoring deprecations or supported-version differences.
- Forgetting listener, worker, or resource cleanup.

## Key takeaways

- Verify the exact API for the runtime you use.
- Build a small example before adopting a pattern.
- Include solved practice and failure cases in your review.

| Previous: [Chapter 106 - Choose Raspberry Pi Components](./106-choose-raspberry-pi-components.md) | [Course home](../README.md) | Next: [Chapter 108 - Navigate the Built-In Module Reference](./108-navigate-the-built-in-module-reference.md) |


## References

- [Node.js documentation](https://nodejs.org/docs/latest/api/)

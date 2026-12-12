# Chapter 074 - Debug Node.js Applications

| Previous: [Chapter 073 - Use WebSockets Directly](./073-use-websockets-directly.md) | [Course home](../README.md) | Next: [Chapter 075 - Test Node.js Code](./075-test-nodejs-code.md) |

**Section:** Quality and testing  
**Prerequisites:** HTTP APIs, asynchronous JavaScript, and error handling  
**Core idea:** Debugging combines reproduction, observation, hypothesis, and a small verified fix.

## How it works

For everyday work, use breakpoints, watch expressions, stack traces, and structured logs in a local development environment. Reproduce the smallest failing case, inspect inputs and state, form one hypothesis, and verify the fix with a regression test. Never expose a debugger port publicly.

## Example

~~~js
import inspect from "node:inspector/promises";

const session = new inspect.Session();
session.connect();
try {
  await session.post("Runtime.enable");
  const result = await session.post("Runtime.evaluate", {
    expression: "1 + 2"
  });
  console.log(result.result.value);
} finally {
  session.disconnect();
}
~~~

Production code needs explicit authentication, authorization, limits, validation, and cleanup. Keep this example focused on the concept and build those controls before exposing it to real users.

## A second practical pattern

Write down the expected message or failure shape and test both sides of the connection. For debugging, preserve a safe reproduction and verify the fix with a regression check. For APIs, keep the schema and public contract smaller than internal data.

## Solved questions

1. **What is the main concept?** Debugging combines reproduction, observation, hypothesis, and a small verified fix.
2. **What should be validated?** Every request, event, message, and identity that crosses a trust boundary.
3. **How do you know a fix worked?** Repeat the original reproduction and run a regression test.

## Exercises with solved answers

### Exercise 1

What is the first step when a bug report is hard to reproduce?

**Solution:** Capture exact inputs and environment details, then make the smallest repeatable reproduction.

### Exercise 2

Name one failure or abuse case to test.

**Solution:** Test unauthenticated access, invalid payload, oversized input, disconnects, or intermittent dependency failure as appropriate.

## Coding challenge: Build a small verified feature

Create a debugging checklist for a request that intermittently fails.

**Solved solution:** Record a request id and safe structured context, check timing and dependency failures, reproduce with controlled inputs, inspect traces and logs, isolate one hypothesis, and add a regression test.

## Common mistakes

- Trusting a client because it is connected.
- Omitting limits on messages, queries, or connections.
- Debugging production through a publicly exposed inspector.
- Fixing symptoms without reproducing them.

## Key takeaways

- Treat all incoming data as untrusted.
- Apply authorization and resource limits.
- Reproduce, observe, fix, and verify.

| Previous: [Chapter 073 - Use WebSockets Directly](./073-use-websockets-directly.md) | [Course home](../README.md) | Next: [Chapter 075 - Test Node.js Code](./075-test-nodejs-code.md) |


## References

- [Node.js debugging guide](https://nodejs.org/en/learn/getting-started/debugging)

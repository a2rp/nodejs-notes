# Chapter 027 - Work with Events

| Previous: [Chapter 026 - Parse and Build URLs](./026-parse-and-build-urls.md) | [Course home](../README.md) | Next: [Chapter 028 - Process Data with Streams](./028-process-data-with-streams.md) |

**Section:** Core modules  
**Prerequisites:** JavaScript functions, objects, and basic error handling  
**Core idea:** Event emitters let one part of a program announce named events and another part respond.

## How it works

Use on to register a listener and emit to notify listeners. EventEmitter calls listeners synchronously in registration order. Remove listeners when their lifetime ends, and handle the special error event deliberately.

## Example: use the built-in API

~~~js
const { EventEmitter } = require("node:events");

const bus = new EventEmitter();
bus.on("order-created", order => {
  console.log("New order:", order.id);
});
bus.emit("order-created", { id: 42 });
~~~

Keep the operation in a function so it can be reused and tested. Check the official behavior of each option in the runtime documentation available with your installed version; do not guess at edge cases.

## Another practical pattern

A useful second step is to validate input, perform one focused operation, and return a plain value. Let the caller decide whether to print, store, or send that result. This makes code easier to reuse and test.

## Solved questions

1. **What does this module help a program do?** Event emitters let one part of a program announce named events and another part respond.
2. **What is a good reason to wrap the operation in a function?** It makes behavior reusable, easier to test, and easier to give clear inputs and outputs.
3. **What should happen when the operation fails?** The error should reach a caller that can respond appropriately; do not hide it.

## Exercises with solved answers

### Exercise 1

Register a listener for a payment-completed event.

**Solution:** Use emitter.on('payment-completed', handler) and accept the payment details as the handler argument.

### Exercise 2

Name one edge case to test.

**Solution:** Test empty or malformed input, an unavailable resource, or a listener/consumer failure, depending on the operation.

## Coding challenge: Build a small utility

Create a tiny event-driven checkout flow that emits started, completed, and failed events.

**Solved solution:** Create an EventEmitter, register one listener per event, emit started before work, then emit exactly one terminal event. Ensure an error does not produce both completed and failed.

## Common mistakes

- Assuming a machine, input, or event is always available.
- Ignoring failure and cleanup paths.
- Building unbounded work that can consume too much memory.

## Key takeaways

- Use built-in modules for focused, well-defined tasks.
- Validate inputs and handle failures explicitly.
- Prefer reusable functions and test normal and edge cases.

| Previous: [Chapter 026 - Parse and Build URLs](./026-parse-and-build-urls.md) | [Course home](../README.md) | Next: [Chapter 028 - Process Data with Streams](./028-process-data-with-streams.md) |


## References

- [Events API](https://nodejs.org/api/events.html)

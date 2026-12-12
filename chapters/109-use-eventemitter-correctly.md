# Chapter 109 - Use EventEmitter Correctly

| Previous: [Chapter 108 - Navigate the Built-In Module Reference](./108-navigate-the-built-in-module-reference.md) | [Course home](../README.md) | Next: [Chapter 110 - Use Worker Threads Correctly](./110-use-worker-threads-correctly.md) |

**Section:** Reference guide  
**Prerequisites:** Node.js fundamentals and asynchronous programming  
**Core idea:** EventEmitter is the base event pattern used by many Node APIs and application components.

## What to remember

Listeners run synchronously when emitted. Remove listeners when their owner is done, avoid duplicate registrations, and handle error events deliberately. Use once for one-time listeners. Do not use events when a direct return value or promise expresses the relationship better.

## Example

~~~js
const { EventEmitter } = require("node:events");

class JobQueue extends EventEmitter {
  complete(job) {
    this.emit("completed", job);
  }
}

const queue = new JobQueue();
queue.on("completed", job => console.log(job.id));
queue.complete({ id: "job-1" });
~~~

Before using any API, confirm its behavior and availability in the Node version used by the project. Prefer the smallest API that meets the requirement and test its error and cleanup behavior.

## A second practical pattern

Write a tiny example in isolation, then add it to a project behind a clear function. Include one success case, one failure case, and one cleanup or boundary case.

## Solved questions

1. **What should this chapter help you understand?** EventEmitter is the base event pattern used by many Node APIs and application components.
2. **How should you confirm runtime behavior?** Check the installed version's built-in API documentation and run a focused local experiment.
3. **What should a test include?** Expected output, an invalid or failing case, and cleanup where resources are involved.

## Exercises with solved answers

### Exercise 1

How can you listen only for the next occurrence?

**Solution:** Use emitter.once(eventName, listener).

### Exercise 2

Name one common misuse.

**Solution:** Relying on assumed behavior without checking version, errors, ordering, or resource cleanup.

## Coding challenge: Demonstrate the API

Create an emitter that reports job started, completed, and failed exactly once.

**Solved solution:** Register listeners, emit started once, then emit one terminal event after work settles. Use once for one-time consumers and ensure failure does not also emit completed.

## Common mistakes

- Guessing API details from memory.
- Ignoring deprecations or supported-version differences.
- Forgetting listener, worker, or resource cleanup.

## Key takeaways

- Verify the exact API for the runtime you use.
- Build a small example before adopting a pattern.
- Include solved practice and failure cases in your review.

| Previous: [Chapter 108 - Navigate the Built-In Module Reference](./108-navigate-the-built-in-module-reference.md) | [Course home](../README.md) | Next: [Chapter 110 - Use Worker Threads Correctly](./110-use-worker-threads-correctly.md) |


## References

- [Events API](https://nodejs.org/api/events.html)

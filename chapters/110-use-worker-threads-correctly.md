# Chapter 110 - Use Worker Threads Correctly

| Previous: [Chapter 109 - Use EventEmitter Correctly](./109-use-eventemitter-correctly.md) | [Course home](../README.md) | Next: [Chapter 111 - Use Cipher APIs Safely](./111-encrypt-with-cipher-apis.md) |

**Section:** Reference guide  
**Prerequisites:** Node.js fundamentals and asynchronous programming  
**Core idea:** Worker threads exchange messages with a parent and can move CPU-heavy JavaScript off the main event loop.

## What to remember

Workers have separate execution contexts and communicate through messages or deliberate shared memory. Validate message shape, bound worker count, handle errors and exits, and consider startup overhead. A pool is usually better than spawning a worker for every small task.

## Example

~~~js
const { Worker, isMainThread, parentPort, workerData } =
  require("node:worker_threads");

if (isMainThread) {
  const worker = new Worker(__filename, { workerData: 7 });
  worker.once("message", console.log);
} else {
  parentPort.postMessage(workerData * workerData);
}
~~~

Before using any API, confirm its behavior and availability in the Node version used by the project. Prefer the smallest API that meets the requirement and test its error and cleanup behavior.

## A second practical pattern

Write a tiny example in isolation, then add it to a project behind a clear function. Include one success case, one failure case, and one cleanup or boundary case.

## Solved questions

1. **What should this chapter help you understand?** Worker threads exchange messages with a parent and can move CPU-heavy JavaScript off the main event loop.
2. **How should you confirm runtime behavior?** Check the installed version's built-in API documentation and run a focused local experiment.
3. **What should a test include?** Expected output, an invalid or failing case, and cleanup where resources are involved.

## Exercises with solved answers

### Exercise 1

Should a worker be created for a tiny addition on every request?

**Solution:** Usually no; creation overhead can exceed the calculation. Use a bounded pool for repeated CPU-heavy tasks.

### Exercise 2

Name one common misuse.

**Solution:** Relying on assumed behavior without checking version, errors, ordering, or resource cleanup.

## Coding challenge: Demonstrate the API

Design a worker pool API that rejects work after shutdown.

**Solved solution:** Track a fixed set of workers, a bounded queue, and a closed state. Reject new jobs after close, settle every pending promise, and terminate workers after current jobs finish or a timeout.

## Common mistakes

- Guessing API details from memory.
- Ignoring deprecations or supported-version differences.
- Forgetting listener, worker, or resource cleanup.

## Key takeaways

- Verify the exact API for the runtime you use.
- Build a small example before adopting a pattern.
- Include solved practice and failure cases in your review.

| Previous: [Chapter 109 - Use EventEmitter Correctly](./109-use-eventemitter-correctly.md) | [Course home](../README.md) | Next: [Chapter 111 - Use Cipher APIs Safely](./111-encrypt-with-cipher-apis.md) |


## References

- [Worker threads API](https://nodejs.org/api/worker_threads.html)

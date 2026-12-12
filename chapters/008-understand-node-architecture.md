# Chapter 008 - Understand Node.js Architecture

| Previous: [Chapter 007 - ](./007-understand-v8.md) | [Course home](../README.md) | Next: [Chapter 009 - Follow the Event Loop](./009-follow-the-event-loop.md) |

**Section:** Runtime foundations  
**Prerequisites:** Chapters 007 and basic asynchronous JavaScript  
**Core idea:** Node runs JavaScript on an event loop and delegates many operating-system operations through runtime components. This lets one process handle many waiting I/O tasks without creating one JavaScript thread per connection.

## A simplified request path

~~~text
JavaScript callback
       |
Node core API
       |
libuv / operating system
       |
I/O completion event returns to the event loop
~~~

This is a learning model, not a promise that every operation uses the same thread pool. Network I/O, filesystem work, and CPU-heavy JavaScript have different constraints.

## Do not block the event loop

~~~js
const started = Date.now();
while (Date.now() - started < 500) {
  // CPU work blocks JavaScript callbacks during this interval.
}
console.log("CPU task finished");
~~~

A long synchronous loop delays timers and incoming request callbacks in the same process. Use streaming, asynchronous APIs, or worker threads for appropriate workloads.

## Let I/O wait asynchronously

~~~js
const fs = require("node:fs/promises");

async function readSettings() {
  const text = await fs.readFile("settings.json", "utf8");
  return JSON.parse(text);
}

readSettings().then(console.log).catch(console.error);
~~~

While the file operation is pending, the event loop can process other ready work.

## Quick questions with solved answers

1. **Does Node create one JavaScript thread per incoming request?** No, JavaScript callbacks are generally coordinated through the event loop.
2. **What can block request handling?** Long synchronous CPU work.
3. **Should asynchronous I/O be written with synchronous filesystem calls in a server?** Usually no; use async APIs when responsiveness matters.

## Exercises with solved answers

### Exercise 1: Identify blocking work

A large synchronous loop runs in a request handler. What is the risk?

**Solution:** It occupies the JavaScript thread and delays unrelated callbacks and requests handled by that process.

### Exercise 2: Use an asynchronous file API

**Solution:**

~~~js
const fs = require("node:fs/promises");
fs.readFile("notes.txt", "utf8")
  .then(text => console.log(text))
  .catch(error => console.error(error.message));
~~~

## Coding challenge: Keep the server responsive

Rewrite a blocking delay with a timer-based wait.

**Solved solution:**

~~~js
function wait(milliseconds) {
  return new Promise(resolve => setTimeout(resolve, milliseconds));
}

wait(500).then(() => console.log("Wait complete"));
~~~

## Common mistakes

- Assuming asynchronous syntax makes CPU-heavy JavaScript non-blocking.
- Believing every I/O API uses the same worker pool.
- Using synchronous filesystem operations in latency-sensitive request paths.

## Key takeaways

- The event loop coordinates ready callbacks.
- Async I/O lets a process do other work while operations wait.
- Long CPU tasks still block JavaScript and need a different strategy.

| Previous: [Chapter 007 - ](./007-understand-v8.md) | [Course home](../README.md) | Next: [Chapter 009 - Follow the Event Loop](./009-follow-the-event-loop.md) |


## References

- [Node.js documentation](https://nodejs.org/en/learn)

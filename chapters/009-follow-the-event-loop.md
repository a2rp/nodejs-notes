# Chapter 009 - Follow the Event Loop

| Previous: [Chapter 008 - ](./008-understand-node-architecture.md) | [Course home](../README.md) | Next: [Chapter 010 - Run Asynchronous Work](./010-run-asynchronous-work.md) |

**Section:** Asynchronous JavaScript  
**Prerequisites:** Chapters 008 and 010  
**Core idea:** The event loop runs JavaScript callbacks when the current stack is clear and work is ready. Promise jobs and timer callbacks have different scheduling rules; do not depend on incidental ordering across environments.

## Observe synchronous and promise work

~~~js
console.log("A");

Promise.resolve().then(() => console.log("Promise job"));

console.log("B");
~~~

The synchronous output is A then B. The promise callback runs after the current synchronous stack completes.

## Timer callbacks run later

~~~js
console.log("Start");
setTimeout(() => console.log("Timer"), 0);
console.log("Finish");
~~~

The immediate output is Start then Finish. A zero delay means eligible for a later timer turn, not execute immediately.

## Node scheduling details

~~~js
setImmediate(() => console.log("Immediate"));
process.nextTick(() => console.log("Next tick"));
Promise.resolve().then(() => console.log("Promise job"));
~~~

Ordering can depend on the surrounding phase and Node version details. Prefer code that depends on documented ordering only, and avoid using process.nextTick recursively because it can starve I/O.

## Quick questions with solved answers

1. **When do promise callbacks run relative to the current synchronous stack?** After it completes.
2. **Does setTimeout(fn, 0) run immediately?** No; it schedules a later timer callback.
3. **What can recursive nextTick scheduling cause?** It can delay I/O by continually filling the next-tick queue.

## Exercises with solved answers

### Exercise 1: Predict synchronous output

**Solution:** In the first example, A and B print before Promise job.

### Exercise 2: Schedule a later log

**Solution:**

~~~js
setTimeout(() => console.log("Later"), 0);
console.log("Now");
~~~

Now prints before Later.

## Coding challenge: Trace task order

Write a script with one synchronous log, one promise callback, and one timer callback. Explain the observed order.

**Solved solution:**

~~~js
console.log("sync");
Promise.resolve().then(() => console.log("promise"));
setTimeout(() => console.log("timer"), 0);
~~~

Typical output is sync, promise, timer. Keep event-loop examples small and do not generalize this order to every API callback.

## Common mistakes

- Treating a zero-millisecond timer as synchronous.
- Assuming every asynchronous API shares one queue.
- Starving I/O with recursive next-tick scheduling.

## Key takeaways

- The current JavaScript stack runs to completion.
- Promise jobs run after synchronous code yields.
- Timers and other callbacks run when their phase is reached.

| Previous: [Chapter 008 - ](./008-understand-node-architecture.md) | [Course home](../README.md) | Next: [Chapter 010 - Run Asynchronous Work](./010-run-asynchronous-work.md) |


## References

- [The Node.js event loop](https://nodejs.org/en/learn/asynchronous-work/event-loop-timers-and-nexttick)

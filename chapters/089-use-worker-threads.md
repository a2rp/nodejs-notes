# Chapter 089 - Use Worker Threads

| Previous: [Chapter 088 - Scale with Cluster Workers](./088-scale-with-cluster-workers.md) | [Course home](../README.md) | Next: [Chapter 090 - Design Microservices](./090-design-microservices.md) |

**Section:** Processes and concurrency  
**Prerequisites:** Processes, asynchronous JavaScript, and performance basics  
**Core idea:** Worker threads run JavaScript in parallel and are useful for CPU-heavy work that would block the main event loop.

## How it works

Use workers for CPU-bound tasks, not ordinary asynchronous I/O that already has efficient APIs. Bound the worker pool, handle message and error paths, and avoid creating a new worker for every tiny operation. Transfer or share data deliberately.

## Example

~~~js
const { Worker } = require("node:worker_threads");

function runWorker(data) {
  return new Promise((resolve, reject) => {
    const worker = new Worker("./worker.js", { workerData: data });
    worker.once("message", resolve);
    worker.once("error", reject);
    worker.once("exit", code => {
      if (code !== 0) reject(new Error("Worker exited with code " + code));
    });
  });
}
~~~

Keep process and thread creation bounded. Define how work is cancelled, how failures return to the caller, and how the service exits without losing important data.

## A second practical pattern

Measure the work before choosing concurrency. For distributed systems, document ownership of data, timeouts, retry rules, and what happens when one dependency is unavailable.

## Solved questions

1. **When is this approach useful?** Worker threads run JavaScript in parallel and are useful for CPU-heavy work that would block the main event loop.
2. **What is a common limitation?** It adds resource, memory, and failure-management costs.
3. **What should be bounded?** Concurrency, queue length, output size, timeouts, and retries.

## Exercises with solved answers

### Exercise 1

Which is a better worker-thread task: hashing a large dataset or reading one file asynchronously?

**Solution:** A large CPU-bound hash task; use asynchronous filesystem APIs for one file read.

### Exercise 2

Name one failure case to plan for.

**Solution:** Child exit, worker crash, saturated queue, network timeout, or partial service failure, depending on the design.

## Coding challenge: Design bounded background work

Design a worker pool for image resizing.

**Solved solution:** Maintain a fixed number of workers, queue bounded jobs, return results through promises, handle worker failures and replacement, and apply backpressure when the queue is full.

## Common mistakes

- Using shell command strings with untrusted input.
- Creating unlimited workers or child processes.
- Retrying non-idempotent work blindly.
- Splitting a system into services without operational need.

## Key takeaways

- Choose the simplest concurrency model that fits the task.
- Bound work and plan failures, cancellation, and shutdown.
- Measure resource use and operational complexity.

| Previous: [Chapter 088 - Scale with Cluster Workers](./088-scale-with-cluster-workers.md) | [Course home](../README.md) | Next: [Chapter 090 - Design Microservices](./090-design-microservices.md) |


## References

- [Worker threads API](https://nodejs.org/api/worker_threads.html)

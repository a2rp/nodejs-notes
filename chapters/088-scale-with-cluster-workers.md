# Chapter 088 - Scale with Cluster Workers

| Previous: [Chapter 087 - Run Child Processes](./087-run-child-processes.md) | [Course home](../README.md) | Next: [Chapter 089 - Use Worker Threads](./089-use-worker-threads.md) |

**Section:** Processes and concurrency  
**Prerequisites:** Processes, asynchronous JavaScript, and performance basics  
**Core idea:** The cluster module can start multiple Node processes that share a server port and use multiple CPU cores.

## How it works

Cluster workers are separate processes with independent memory. Shared sessions and caches need an external shared store. Add restart limits and health monitoring; careless restart loops can make outages worse. In containers, process managers or orchestration may already manage replicas.

## Example

~~~js
const cluster = require("node:cluster");
const os = require("node:os");
const http = require("node:http");

if (cluster.isPrimary) {
  for (let i = 0; i < os.availableParallelism(); i++) cluster.fork();
} else {
  http.createServer((req, res) => res.end("worker " + process.pid))
    .listen(3000);
}
~~~

Keep process and thread creation bounded. Define how work is cancelled, how failures return to the caller, and how the service exits without losing important data.

## A second practical pattern

Measure the work before choosing concurrency. For distributed systems, document ownership of data, timeouts, retry rules, and what happens when one dependency is unavailable.

## Solved questions

1. **When is this approach useful?** The cluster module can start multiple Node processes that share a server port and use multiple CPU cores.
2. **What is a common limitation?** It adds resource, memory, and failure-management costs.
3. **What should be bounded?** Concurrency, queue length, output size, timeouts, and retries.

## Exercises with solved answers

### Exercise 1

Do cluster workers share ordinary JavaScript objects?

**Solution:** No. Each worker is a separate process with its own memory.

### Exercise 2

Name one failure case to plan for.

**Solution:** Child exit, worker crash, saturated queue, network timeout, or partial service failure, depending on the design.

## Coding challenge: Design bounded background work

Plan a cluster worker shutdown strategy.

**Solved solution:** Stop accepting new work on a termination signal, allow in-flight requests a bounded drain period, close resources, then exit. Restart failed workers with backoff and observe health.

## Common mistakes

- Using shell command strings with untrusted input.
- Creating unlimited workers or child processes.
- Retrying non-idempotent work blindly.
- Splitting a system into services without operational need.

## Key takeaways

- Choose the simplest concurrency model that fits the task.
- Bound work and plan failures, cancellation, and shutdown.
- Measure resource use and operational complexity.

| Previous: [Chapter 087 - Run Child Processes](./087-run-child-processes.md) | [Course home](../README.md) | Next: [Chapter 089 - Use Worker Threads](./089-use-worker-threads.md) |


## References

- [Cluster API](https://nodejs.org/api/cluster.html)

# Chapter 087 - Run Child Processes

| Previous: [Chapter 086 - Measure Node.js Performance](./086-measure-nodejs-performance.md) | [Course home](../README.md) | Next: [Chapter 088 - Scale with Cluster Workers](./088-scale-with-cluster-workers.md) |

**Section:** Processes and concurrency  
**Prerequisites:** Processes, asynchronous JavaScript, and performance basics  
**Core idea:** Child processes run separate programs or commands outside the current JavaScript execution context.

## How it works

Prefer execFile or spawn with an argument array over constructing a shell command from user input. Set timeouts, output limits, and environment carefully. Handle exit codes, signals, and child errors, and terminate children during shutdown.

## Example

~~~js
const { execFile } = require("node:child_process");
const { promisify } = require("node:util");

const execFileAsync = promisify(execFile);

async function getNodeVersion() {
  const { stdout } = await execFileAsync("node", ["--version"]);
  return stdout.trim();
}

getNodeVersion().then(console.log).catch(console.error);
~~~

Keep process and thread creation bounded. Define how work is cancelled, how failures return to the caller, and how the service exits without losing important data.

## A second practical pattern

Measure the work before choosing concurrency. For distributed systems, document ownership of data, timeouts, retry rules, and what happens when one dependency is unavailable.

## Solved questions

1. **When is this approach useful?** Child processes run separate programs or commands outside the current JavaScript execution context.
2. **What is a common limitation?** It adds resource, memory, and failure-management costs.
3. **What should be bounded?** Concurrency, queue length, output size, timeouts, and retries.

## Exercises with solved answers

### Exercise 1

Why is interpolating user text into a shell command dangerous?

**Solution:** It can allow shell metacharacters to execute unintended commands. Use a fixed executable and separate argument array.

### Exercise 2

Name one failure case to plan for.

**Solution:** Child exit, worker crash, saturated queue, network timeout, or partial service failure, depending on the design.

## Coding challenge: Design bounded background work

Run a trusted helper program with one validated argument and a timeout.

**Solved solution:** Use spawn or execFile with a fixed command and argument array, validate the argument, set a timeout/output policy, and handle error and close events.

## Common mistakes

- Using shell command strings with untrusted input.
- Creating unlimited workers or child processes.
- Retrying non-idempotent work blindly.
- Splitting a system into services without operational need.

## Key takeaways

- Choose the simplest concurrency model that fits the task.
- Bound work and plan failures, cancellation, and shutdown.
- Measure resource use and operational complexity.

| Previous: [Chapter 086 - Measure Node.js Performance](./086-measure-nodejs-performance.md) | [Course home](../README.md) | Next: [Chapter 088 - Scale with Cluster Workers](./088-scale-with-cluster-workers.md) |


## References

- [Child process API](https://nodejs.org/api/child_process.html)

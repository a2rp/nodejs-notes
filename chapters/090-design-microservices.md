# Chapter 090 - Design Microservices

| Previous: [Chapter 089 - Use Worker Threads](./089-use-worker-threads.md) | [Course home](../README.md) | Next: [Chapter 091 - Use WebAssembly from Node.js](./091-use-webassembly-from-nodejs.md) |

**Section:** Distributed systems  
**Prerequisites:** Processes, asynchronous JavaScript, and performance basics  
**Core idea:** Microservices split a system into independently deployable services around clear business capabilities.

## How it works

A service boundary adds network failure, versioning, observability, and deployment work. Start with clear module boundaries in one deployable app unless independent scaling or ownership justifies distribution. Use timeouts, retries with backoff, idempotency, and correlation ids when services communicate.

## Example

~~~js
async function createOrder(order, dependencies) {
  const validated = validateOrder(order);
  const customer = await dependencies.customers.get(validated.customerId);
  if (!customer.active) throw new Error("Customer is inactive");

  return dependencies.orders.save({
    ...validated,
    customerName: customer.name
  });
}
~~~

Keep process and thread creation bounded. Define how work is cancelled, how failures return to the caller, and how the service exits without losing important data.

## A second practical pattern

Measure the work before choosing concurrency. For distributed systems, document ownership of data, timeouts, retry rules, and what happens when one dependency is unavailable.

## Solved questions

1. **When is this approach useful?** Microservices split a system into independently deployable services around clear business capabilities.
2. **What is a common limitation?** It adds resource, memory, and failure-management costs.
3. **What should be bounded?** Concurrency, queue length, output size, timeouts, and retries.

## Exercises with solved answers

### Exercise 1

Why not split every feature into a separate service immediately?

**Solution:** Each service adds deployment, network, monitoring, security, and consistency complexity.

### Exercise 2

Name one failure case to plan for.

**Solution:** Child exit, worker crash, saturated queue, network timeout, or partial service failure, depending on the design.

## Coding challenge: Design bounded background work

Design an order and inventory service interaction that tolerates a timeout.

**Solved solution:** Set a bounded timeout, use an idempotency key, model pending/confirmed states, use retries with backoff only for safe operations, and provide reconciliation for partial failures.

## Common mistakes

- Using shell command strings with untrusted input.
- Creating unlimited workers or child processes.
- Retrying non-idempotent work blindly.
- Splitting a system into services without operational need.

## Key takeaways

- Choose the simplest concurrency model that fits the task.
- Bound work and plan failures, cancellation, and shutdown.
- Measure resource use and operational complexity.

| Previous: [Chapter 089 - Use Worker Threads](./089-use-worker-threads.md) | [Course home](../README.md) | Next: [Chapter 091 - Use WebAssembly from Node.js](./091-use-webassembly-from-nodejs.md) |


## References

- [Node.js application architecture](https://nodejs.org/en/learn/getting-started/introduction-to-nodejs)

# Chapter 086 - Measure Node.js Performance

| Previous: [Chapter 085 - Observe Application Health](./085-observe-application-health.md) | [Course home](../README.md) | Next: [Chapter 087 - Run Child Processes](./087-run-child-processes.md) |

**Section:** Performance  
**Prerequisites:** Node.js server, environment configuration, and basic HTTP  
**Core idea:** Performance work starts with measurement, then targets the bottleneck that affects users.

## How it works

Measure latency and throughput under representative load. Profile CPU and memory before optimizing. Look for slow queries, excessive serialization, blocking work, unbounded concurrency, and memory retention. Set budgets and compare before-and-after behavior.

## Example

~~~js
import { performance } from "node:perf_hooks";

const start = performance.now();
const result = [1, 2, 3, 4].reduce((sum, value) => sum + value, 0);
const durationMs = performance.now() - start;

console.log({ result, durationMs });
~~~

Make operational behavior explicit: define what the service considers healthy, how it reports failure, and how it exits safely. Keep sensitive details out of public responses and logs.

## A second practical pattern

Test the behavior under ordinary load and one failure scenario. Record a baseline before tuning. Use a bounded timeout for dependency checks and avoid work that can grow without limits.

## Solved questions

1. **What is this practice for?** Performance work starts with measurement, then targets the bottleneck that affects users.
2. **What should not be exposed?** Credentials, private user data, stack traces, and infrastructure details.
3. **How should a performance or reliability change be judged?** Compare measured behavior against a baseline and verify the relevant user-facing outcome.

## Exercises with solved answers

### Exercise 1

Why is measuring on a tiny sample insufficient?

**Solution:** It may hide realistic workload, contention, and tail latency seen under production-like load.

### Exercise 2

Name one useful operational signal.

**Solution:** Request latency, error rate, CPU/memory usage, queue depth, or dependency availability, depending on the service.

## Coding challenge: Improve service operations

Create a benchmark plan for an API endpoint.

**Solved solution:** Define representative data and concurrency, warm the service, measure throughput and p50/p95/p99 latency, record CPU and memory, repeat runs, and compare a baseline with one change.

## Common mistakes

- Running privileged or unmaintained deployment images.
- Logging secrets or entire payloads.
- Confusing liveness with readiness.
- Optimizing without a representative measurement.

## Key takeaways

- Deploy reproducibly with least privilege.
- Use logs, metrics, and traces with privacy in mind.
- Measure real bottlenecks before changing code.

| Previous: [Chapter 085 - Observe Application Health](./085-observe-application-health.md) | [Course home](../README.md) | Next: [Chapter 087 - Run Child Processes](./087-run-child-processes.md) |


## References

- [Performance hooks API](https://nodejs.org/api/perf_hooks.html)

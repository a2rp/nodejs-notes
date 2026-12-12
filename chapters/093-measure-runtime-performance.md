# Chapter 093 - Measure Runtime Performance

| Previous: [Chapter 092 - Build with HTTP2](./092-build-with-http2.md) | [Course home](../README.md) | Next: [Chapter 094 - Use the VM Module Carefully](./094-use-the-vm-module-carefully.md) |

**Section:** Advanced runtime  
**Prerequisites:** Node.js fundamentals and production basics  
**Core idea:** Performance hooks provide high-resolution timing and event-loop performance measurements.

## How it works

Use performance marks around meaningful operations and monitor event-loop delay when responsiveness matters. Avoid high-volume measurement that creates overhead. Clear old marks and measures in long-running tools, and pair timing data with CPU, memory, throughput, and latency.

## Example

~~~js
const { performance, PerformanceObserver } = require("node:perf_hooks");

const observer = new PerformanceObserver(list => {
  for (const entry of list.getEntries()) {
    console.log(entry.name, entry.duration);
  }
});
observer.observe({ entryTypes: ["measure"] });

performance.mark("work:start");
const total = [1, 2, 3].reduce((sum, n) => sum + n, 0);
performance.mark("work:end");
performance.measure("sum-work", "work:start", "work:end");
console.log(total);
~~~

This API is specialized. Use it only when the application requirement justifies the added complexity. Keep credentials and untrusted input away from evaluation boundaries, and test resource and failure behavior.

## A second practical pattern

Measure before optimizing, test through the same proxy and client path used in deployment, and document any protocol or isolation assumptions. Prefer a simpler built-in approach if it meets the requirement.

## Solved questions

1. **What does this advanced feature offer?** Performance hooks provide high-resolution timing and event-loop performance measurements.
2. **What limitation is easy to overlook?** A specialized runtime feature does not automatically improve speed or guarantee security.
3. **What should be done before production use?** Validate the threat model, measure the workload, and test deployment-path behavior.

## Exercises with solved answers

### Exercise 1

What does a high-resolution timer help measure?

**Solution:** Elapsed duration of a code section more precisely than coarse wall-clock timing.

### Exercise 2

Name a relevant test or measurement.

**Solution:** Test protocol negotiation, boundary conversion, timeout behavior, or resource consumption according to the feature.

## Coding challenge: Evaluate the feature

Instrument an API service's expensive operation.

**Solved solution:** Add marks around the operation, observe measurements with a controlled sampling strategy, correlate with request ids, and remove or bound stored entries.

## Common mistakes

- Treating an advanced API as a security boundary without evidence.
- Assuming a performance benefit without measurement.
- Ignoring protocol and deployment infrastructure behavior.

## Key takeaways

- Understand the feature's scope and limitations.
- Apply isolation and resource controls for untrusted work.
- Measure realistic behavior before adopting complexity.

| Previous: [Chapter 092 - Build with HTTP2](./092-build-with-http2.md) | [Course home](../README.md) | Next: [Chapter 094 - Use the VM Module Carefully](./094-use-the-vm-module-carefully.md) |


## References

- [Performance hooks API](https://nodejs.org/api/perf_hooks.html)

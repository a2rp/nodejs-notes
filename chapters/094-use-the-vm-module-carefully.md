# Chapter 094 - Use the VM Module Carefully

| Previous: [Chapter 093 - Measure Runtime Performance](./093-measure-runtime-performance.md) | [Course home](../README.md) | Next: [Chapter 095 - Configure TLS Connections](./095-configure-tls-connections.md) |

**Section:** Advanced runtime  
**Prerequisites:** Node.js fundamentals and production basics  
**Core idea:** The VM module evaluates JavaScript in V8 contexts, but it is not a security sandbox for untrusted code.

## How it works

A context separates globals for controlled evaluation but does not make hostile code safe. Never use it as the only boundary for executing user-supplied scripts. For untrusted workloads, use a stronger isolation boundary with resource limits and restricted capabilities.

## Example

~~~js
const vm = require("node:vm");

const context = vm.createContext({ value: 5 });
const result = vm.runInContext("value * 2", context, {
  timeout: 100
});
console.log(result);
~~~

This API is specialized. Use it only when the application requirement justifies the added complexity. Keep credentials and untrusted input away from evaluation boundaries, and test resource and failure behavior.

## A second practical pattern

Measure before optimizing, test through the same proxy and client path used in deployment, and document any protocol or isolation assumptions. Prefer a simpler built-in approach if it meets the requirement.

## Solved questions

1. **What does this advanced feature offer?** The VM module evaluates JavaScript in V8 contexts, but it is not a security sandbox for untrusted code.
2. **What limitation is easy to overlook?** A specialized runtime feature does not automatically improve speed or guarantee security.
3. **What should be done before production use?** Validate the threat model, measure the workload, and test deployment-path behavior.

## Exercises with solved answers

### Exercise 1

Can vm.runInContext alone safely execute arbitrary user scripts?

**Solution:** No. The VM module is not a complete security sandbox.

### Exercise 2

Name a relevant test or measurement.

**Solution:** Test protocol negotiation, boundary conversion, timeout behavior, or resource consumption according to the feature.

## Coding challenge: Evaluate the feature

Choose an architecture for running untrusted code snippets.

**Solved solution:** Use isolated processes or containers with no secrets, restricted network and filesystem access, CPU/memory/time limits, and a disposable environment. Treat VM contexts only as a language execution feature.

## Common mistakes

- Treating an advanced API as a security boundary without evidence.
- Assuming a performance benefit without measurement.
- Ignoring protocol and deployment infrastructure behavior.

## Key takeaways

- Understand the feature's scope and limitations.
- Apply isolation and resource controls for untrusted work.
- Measure realistic behavior before adopting complexity.

| Previous: [Chapter 093 - Measure Runtime Performance](./093-measure-runtime-performance.md) | [Course home](../README.md) | Next: [Chapter 095 - Configure TLS Connections](./095-configure-tls-connections.md) |


## References

- [VM API](https://nodejs.org/api/vm.html)

# Chapter 091 - Use WebAssembly from Node.js

| Previous: [Chapter 090 - Design Microservices](./090-design-microservices.md) | [Course home](../README.md) | Next: [Chapter 092 - Build with HTTP2](./092-build-with-http2.md) |

**Section:** Advanced runtime  
**Prerequisites:** Node.js fundamentals and production basics  
**Core idea:** WebAssembly lets Node.js load compiled modules for portable compute-heavy tasks.

## How it works

WebAssembly is useful when portable low-level computation or reuse of compiled code is needed. It does not automatically make a program faster; data conversion and calls have cost. Validate module provenance and expose only the functions the application needs.

## Example

~~~js
const fs = require("node:fs/promises");

async function loadModule() {
  const bytes = await fs.readFile("./math.wasm");
  const { instance } = await WebAssembly.instantiate(bytes);
  console.log(instance.exports.add(3, 4));
}
loadModule().catch(console.error);
~~~

This API is specialized. Use it only when the application requirement justifies the added complexity. Keep credentials and untrusted input away from evaluation boundaries, and test resource and failure behavior.

## A second practical pattern

Measure before optimizing, test through the same proxy and client path used in deployment, and document any protocol or isolation assumptions. Prefer a simpler built-in approach if it meets the requirement.

## Solved questions

1. **What does this advanced feature offer?** WebAssembly lets Node.js load compiled modules for portable compute-heavy tasks.
2. **What limitation is easy to overlook?** A specialized runtime feature does not automatically improve speed or guarantee security.
3. **What should be done before production use?** Validate the threat model, measure the workload, and test deployment-path behavior.

## Exercises with solved answers

### Exercise 1

Does WebAssembly automatically speed up every task?

**Solution:** No. Measure a representative workload; boundary conversion and module calls can outweigh any benefit.

### Exercise 2

Name a relevant test or measurement.

**Solution:** Test protocol negotiation, boundary conversion, timeout behavior, or resource consumption according to the feature.

## Coding challenge: Evaluate the feature

Plan a benchmark comparing JavaScript and a WebAssembly implementation.

**Solved solution:** Use identical inputs and output checks, warm both implementations, measure repeated runs, include conversion costs, and compare realistic workload sizes.

## Common mistakes

- Treating an advanced API as a security boundary without evidence.
- Assuming a performance benefit without measurement.
- Ignoring protocol and deployment infrastructure behavior.

## Key takeaways

- Understand the feature's scope and limitations.
- Apply isolation and resource controls for untrusted work.
- Measure realistic behavior before adopting complexity.

| Previous: [Chapter 090 - Design Microservices](./090-design-microservices.md) | [Course home](../README.md) | Next: [Chapter 092 - Build with HTTP2](./092-build-with-http2.md) |


## References

- [WebAssembly JavaScript API](https://developer.mozilla.org/en-US/docs/WebAssembly/JavaScript_interface)

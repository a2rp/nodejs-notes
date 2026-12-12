# Chapter 041 - Choose a Node Framework

| Previous: [Chapter 040 - Keep Code Style Consistent](./040-keep-code-style-consistent.md) | [Course home](../README.md) | Next: [Chapter 042 - Build Your First Express App](./042-build-your-first-express-app.md) |

**Section:** Web development  
**Prerequisites:** Node.js modules, HTTP basics, and asynchronous JavaScript  
**Core idea:** A web framework organizes routing, middleware, request parsing, and response handling.

## How to think about it

Frameworks reduce repetitive server code but add conventions and dependencies. Compare routing needs, validation, security updates, ecosystem, learning curve, performance measurements for your workload, and deployment support. Choose based on requirements rather than popularity alone.

## Example

~~~js
// A framework choice checklist
const needs = {
  routing: true,
  middleware: true,
  validation: true,
  teamFamiliarity: true,
  deploymentSupport: true
};
console.log(Object.entries(needs).filter(([, needed]) => needed));
~~~

Keep route behavior small and predictable. Separate startup from application construction, validate input before it reaches business logic, and return an appropriate status and response body.

## A second practical example

A useful application has a successful path, a missing-resource path, and an invalid-input path. Add these deliberately instead of relying on incidental framework behavior. Log private diagnostics, but return safe client messages.

## Solved questions

1. **What is the main benefit of this topic?** A web framework organizes routing, middleware, request parsing, and response handling.
2. **Why does ordering matter?** Request processing follows registration and control-flow order.
3. **What should an API do with invalid data?** Reject it with a clear client error and avoid performing the operation.

## Exercises with solved answers

### Exercise 1

Name two criteria to compare before adopting a framework.

**Solution:** Compare maintenance/security support and whether its routing, middleware, and testing model fits the application.

### Exercise 2

Name one useful response case to test.

**Solution:** Test a successful request, invalid input, and a missing resource. Verify status and JSON shape.

## Coding challenge: Build a small application feature

Write a one-page decision record for a small JSON API.

**Solved solution:** State requirements, compare two options against the same criteria, note risks and migration costs, and record a reversible reason for the decision.

## Common mistakes

- Putting middleware after the route that depends on it.
- Sending multiple responses or forgetting to finish a request.
- Trusting client-supplied identifiers and body values.

## Key takeaways

- Frameworks organize HTTP code; they do not remove the need for validation.
- Middleware order and error flow are explicit.
- Design routes and responses consistently.

| Previous: [Chapter 040 - Keep Code Style Consistent](./040-keep-code-style-consistent.md) | [Course home](../README.md) | Next: [Chapter 042 - Build Your First Express App](./042-build-your-first-express-app.md) |


## References

- [Node.js web frameworks](https://nodejs.org/en/learn/getting-started/introduction-to-nodejs)

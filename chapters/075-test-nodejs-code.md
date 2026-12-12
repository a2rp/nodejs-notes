# Chapter 075 - Test Node.js Code

| Previous: [Chapter 074 - Debug Node.js Applications](./074-debug-nodejs-applications.md) | [Course home](../README.md) | Next: [Chapter 076 - Select Testing Approaches](./076-select-testing-approaches.md) |

**Section:** Quality and testing  
**Prerequisites:** JavaScript functions and basic assertions  
**Core idea:** Tests verify expected behavior and help catch regressions as code changes.

## How it works

Unit tests check small functions; integration tests check connected components such as routes and databases; end-to-end tests exercise a user flow. Test behavior rather than implementation details. Include boundaries, invalid inputs, and failures, not just a happy path.

## Example

~~~js
import test from "node:test";
import assert from "node:assert/strict";

function add(a, b) {
  return a + b;
}

test("add returns the sum", () => {
  assert.equal(add(2, 3), 5);
});
~~~

Keep test inputs deterministic. Use clear setup and cleanup, and ensure a failing test exits with a failing status so automated checks can detect it.

## A second practical pattern

For asynchronous behavior, await the operation and assert its result or rejection. For external dependencies, decide whether a test should use a controlled fake or a disposable real service; document the trade-off.

## Solved questions

1. **What does this testing approach verify?** Tests verify expected behavior and help catch regressions as code changes.
2. **What should test names communicate?** The behavior or contract being checked.
3. **How do you reduce flaky tests?** Use isolated data, observable conditions, deterministic setup, and reliable cleanup.

## Exercises with solved answers

### Exercise 1

Which test type checks a function without its database?

**Solution:** A unit test, usually with a deterministic input and expected output.

### Exercise 2

Name one negative test case.

**Solution:** Test invalid input, missing data, denied access, or an expected dependency failure.

## Coding challenge: Add automated coverage

Create a test table for a price calculation.

**Solved solution:** Test zero quantity, regular values, decimal prices, invalid negatives, and rounding behavior. Keep expected outcomes explicit and deterministic.

## Common mistakes

- Testing only the happy path.
- Sharing mutable state between tests.
- Using fixed sleeps instead of waiting for behavior.
- Running destructive test data against production.

## Key takeaways

- Match test type to the boundary being verified.
- Assert behavior with clear names and deterministic inputs.
- Make cleanup and test isolation part of the design.

| Previous: [Chapter 074 - Debug Node.js Applications](./074-debug-nodejs-applications.md) | [Course home](../README.md) | Next: [Chapter 076 - Select Testing Approaches](./076-select-testing-approaches.md) |


## References

- [Node.js test runner](https://nodejs.org/api/test.html)

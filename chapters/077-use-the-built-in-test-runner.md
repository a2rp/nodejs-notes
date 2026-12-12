# Chapter 077 - Use the Built-In Test Runner

| Previous: [Chapter 076 - Select Testing Approaches](./076-select-testing-approaches.md) | [Course home](../README.md) | Next: [Chapter 078 - Test Browser Flows with Playwright](./078-test-browser-flows-with-playwright.md) |

**Section:** Quality and testing  
**Prerequisites:** JavaScript functions and basic assertions  
**Core idea:** Node's built-in test runner provides test discovery, assertions, subtests, and lifecycle hooks without an extra test framework.

## How it works

Use descriptive test names and assertions that explain the expected contract. Async tests can return a promise or use async functions. Avoid shared mutable state between tests; use setup and teardown hooks for temporary resources.

## Example

~~~js
import test from "node:test";
import assert from "node:assert/strict";

test("string utilities", async t => {
  await t.test("trims spaces", () => {
    assert.equal("  note ".trim(), "note");
  });

  await t.test("reports empty input", () => {
    assert.equal("".trim(), "");
  });
});
~~~

Keep test inputs deterministic. Use clear setup and cleanup, and ensure a failing test exits with a failing status so automated checks can detect it.

## A second practical pattern

For asynchronous behavior, await the operation and assert its result or rejection. For external dependencies, decide whether a test should use a controlled fake or a disposable real service; document the trade-off.

## Solved questions

1. **What does this testing approach verify?** Node's built-in test runner provides test discovery, assertions, subtests, and lifecycle hooks without an extra test framework.
2. **What should test names communicate?** The behavior or contract being checked.
3. **How do you reduce flaky tests?** Use isolated data, observable conditions, deterministic setup, and reliable cleanup.

## Exercises with solved answers

### Exercise 1

How can npm run the built-in test runner?

**Solution:** Add a script such as test: node --test and run npm test.

### Exercise 2

Name one negative test case.

**Solution:** Test invalid input, missing data, denied access, or an expected dependency failure.

## Coding challenge: Add automated coverage

Write tests for a function that accepts only positive integers.

**Solved solution:** Test valid 1 and a larger positive number, then test zero, negative, decimal, string, and missing inputs according to the documented error behavior.

## Common mistakes

- Testing only the happy path.
- Sharing mutable state between tests.
- Using fixed sleeps instead of waiting for behavior.
- Running destructive test data against production.

## Key takeaways

- Match test type to the boundary being verified.
- Assert behavior with clear names and deterministic inputs.
- Make cleanup and test isolation part of the design.

| Previous: [Chapter 076 - Select Testing Approaches](./076-select-testing-approaches.md) | [Course home](../README.md) | Next: [Chapter 078 - Test Browser Flows with Playwright](./078-test-browser-flows-with-playwright.md) |


## References

- [Node.js test runner](https://nodejs.org/api/test.html)

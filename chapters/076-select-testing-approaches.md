# Chapter 076 - Select Testing Approaches

| Previous: [Chapter 075 - Test Node.js Code](./075-test-nodejs-code.md) | [Course home](../README.md) | Next: [Chapter 077 - Use the Built-In Test Runner](./077-use-the-built-in-test-runner.md) |

**Section:** Quality and testing  
**Prerequisites:** JavaScript functions and basic assertions  
**Core idea:** A balanced test strategy uses fast unit checks plus integration and end-to-end tests for critical flows.

## How it works

Test doubles can isolate external systems, but excessive mocking may test the mock rather than the application. Use a real disposable database for key integration behavior when practical. Keep end-to-end tests focused because they are slower and can be more fragile.

## Example

~~~js
// A simple test pyramid
const strategy = {
  unit: "many fast isolated checks",
  integration: "fewer component boundary checks",
  endToEnd: "small set of important user journeys"
};
console.log(strategy);
~~~

Keep test inputs deterministic. Use clear setup and cleanup, and ensure a failing test exits with a failing status so automated checks can detect it.

## A second practical pattern

For asynchronous behavior, await the operation and assert its result or rejection. For external dependencies, decide whether a test should use a controlled fake or a disposable real service; document the trade-off.

## Solved questions

1. **What does this testing approach verify?** A balanced test strategy uses fast unit checks plus integration and end-to-end tests for critical flows.
2. **What should test names communicate?** The behavior or contract being checked.
3. **How do you reduce flaky tests?** Use isolated data, observable conditions, deterministic setup, and reliable cleanup.

## Exercises with solved answers

### Exercise 1

Why should end-to-end tests be fewer than unit tests?

**Solution:** They run more slowly and involve more moving parts, so they cost more to maintain and diagnose.

### Exercise 2

Name one negative test case.

**Solution:** Test invalid input, missing data, denied access, or an expected dependency failure.

## Coding challenge: Add automated coverage

Plan tests for creating and retrieving a task through an API.

**Solved solution:** Unit-test validation and service logic, integration-test route and database behavior with a disposable database, and add one end-to-end flow for the user journey.

## Common mistakes

- Testing only the happy path.
- Sharing mutable state between tests.
- Using fixed sleeps instead of waiting for behavior.
- Running destructive test data against production.

## Key takeaways

- Match test type to the boundary being verified.
- Assert behavior with clear names and deterministic inputs.
- Make cleanup and test isolation part of the design.

| Previous: [Chapter 075 - Test Node.js Code](./075-test-nodejs-code.md) | [Course home](../README.md) | Next: [Chapter 077 - Use the Built-In Test Runner](./077-use-the-built-in-test-runner.md) |


## References

- [Node.js testing guide](https://nodejs.org/en/learn/test-runner/introduction)

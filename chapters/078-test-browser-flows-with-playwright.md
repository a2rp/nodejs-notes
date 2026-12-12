# Chapter 078 - Test Browser Flows with Playwright

| Previous: [Chapter 077 - Use the Built-In Test Runner](./077-use-the-built-in-test-runner.md) | [Course home](../README.md) | Next: [Chapter 079 - Configure Environments](./079-configure-environments.md) |

**Section:** Quality and testing  
**Prerequisites:** JavaScript functions and basic assertions  
**Core idea:** Playwright automates browsers to test user-visible flows across pages and interactions.

## How it works

Prefer accessible locators such as roles and labels over brittle CSS selectors. Wait for observable conditions rather than fixed sleeps. Isolate test data and clean it up. Keep credentials in test secrets and never point destructive tests at production.

## Example

~~~js
import { test, expect } from "@playwright/test";

test("user can open the tasks page", async ({ page }) => {
  await page.goto("http://127.0.0.1:3000/tasks");
  await expect(page.getByRole("heading", { name: "Tasks" })).toBeVisible();
});
~~~

Keep test inputs deterministic. Use clear setup and cleanup, and ensure a failing test exits with a failing status so automated checks can detect it.

## A second practical pattern

For asynchronous behavior, await the operation and assert its result or rejection. For external dependencies, decide whether a test should use a controlled fake or a disposable real service; document the trade-off.

## Solved questions

1. **What does this testing approach verify?** Playwright automates browsers to test user-visible flows across pages and interactions.
2. **What should test names communicate?** The behavior or contract being checked.
3. **How do you reduce flaky tests?** Use isolated data, observable conditions, deterministic setup, and reliable cleanup.

## Exercises with solved answers

### Exercise 1

Why are fixed timeouts a weak synchronization strategy?

**Solution:** They can be too short on slow systems and waste time on fast ones. Wait for a specific UI condition instead.

### Exercise 2

Name one negative test case.

**Solution:** Test invalid input, missing data, denied access, or an expected dependency failure.

## Coding challenge: Add automated coverage

Test a form that creates a task and displays it in a list.

**Solved solution:** Navigate to the form, fill labeled fields, submit, then assert the new task appears by visible text. Use isolated test data and wait for the expected UI state.

## Common mistakes

- Testing only the happy path.
- Sharing mutable state between tests.
- Using fixed sleeps instead of waiting for behavior.
- Running destructive test data against production.

## Key takeaways

- Match test type to the boundary being verified.
- Assert behavior with clear names and deterministic inputs.
- Make cleanup and test isolation part of the design.

| Previous: [Chapter 077 - Use the Built-In Test Runner](./077-use-the-built-in-test-runner.md) | [Course home](../README.md) | Next: [Chapter 079 - Configure Environments](./079-configure-environments.md) |


## References

- [Playwright documentation](https://playwright.dev/docs/intro)

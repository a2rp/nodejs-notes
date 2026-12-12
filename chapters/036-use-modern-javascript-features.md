# Chapter 036 - Use Modern JavaScript Features

| Previous: [Chapter 035 - Build Command Line Prompts](./035-build-command-line-prompts.md) | [Course home](../README.md) | Next: [Chapter 037 - Manage Child Processes](./037-manage-node-processes.md) |

**Section:** JavaScript foundations  
**Prerequisites:** JavaScript fundamentals  
**Core idea:** Modern JavaScript syntax offers safer, more expressive ways to work with variables, objects, arrays, and asynchronous code.

## How it works

Use const by default and let when reassignment is required. Optional chaining handles possibly absent properties; nullish coalescing supplies defaults only for null or undefined. Destructuring and spread can improve clarity, but avoid hiding expensive copies or mutation.

## Example

~~~js
const user = { name: "Sam", settings: { theme: "dark" } };
const theme = user.settings?.theme ?? "light";

const scores = [4, 8, 12];
const doubled = scores.map(score => score * 2);

const profile = { ...user, active: true };
console.log(theme, doubled, profile);
~~~

The example is intentionally small. Place reusable behavior in a function and separate input collection from computation. This makes the code easier to test and change.

## Another practical example

In a real command-line or service program, validate the input, use the feature for one clear purpose, and return or display a result that the caller can understand. Add a test for the normal case and a boundary case.

## Solved questions

1. **What problem does this topic address?** Modern JavaScript syntax offers safer, more expressive ways to work with variables, objects, arrays, and asynchronous code.
2. **What should you do with invalid input?** Validate it and return a deliberate message or error.
3. **How can you keep this code maintainable?** Use clear names, small functions, and tests for expected behavior.

## Exercises with solved answers

### Exercise 1

Use optional chaining and a default for a possibly absent profile nickname.

**Solution:** Use profile?.nickname ?? 'Guest'.

### Exercise 2

Give one boundary case to test.

**Solution:** Test empty input, a missing value, an unexpected type, or cancellation, depending on the task.

## Coding challenge: Build a small utility

Transform a list of products into labels containing each name and price, while safely handling a missing list.

**Solved solution:** Normalize products to an empty array, then use map with a template string or concatenation. Do not mutate the input objects.

## Common mistakes

- Treating untrusted input as already valid.
- Forgetting cleanup when a resource or prompt is opened.
- Using clever syntax that makes control flow harder to understand.

## Key takeaways

- Use the feature for a specific, clear purpose.
- Validate boundaries and handle errors intentionally.
- Keep examples testable and readable.

| Previous: [Chapter 035 - Build Command Line Prompts](./035-build-command-line-prompts.md) | [Course home](../README.md) | Next: [Chapter 037 - Manage Child Processes](./037-manage-node-processes.md) |


## References

- [JavaScript reference](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference)

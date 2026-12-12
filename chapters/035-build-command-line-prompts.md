# Chapter 035 - Build Command Line Prompts

| Previous: [Chapter 034 - Use the util Module](./034-use-the-util-module.md) | [Course home](../README.md) | Next: [Chapter 036 - Use Modern JavaScript Features](./036-use-modern-javascript-features.md) |

**Section:** Core modules  
**Prerequisites:** JavaScript fundamentals  
**Core idea:** The readline module reads input line by line and is useful for small interactive command-line tools.

## How it works

Always close the interface so input resources are released. Validate typed values; terminal input is text, even when a number is expected. Handle cancellation or end-of-input where the program must behave cleanly.

## Example

~~~js
const readline = require("node:readline/promises");
const { stdin, stdout } = require("node:process");

async function main() {
  const input = readline.createInterface({ input: stdin, output: stdout });
  try {
    const name = await input.question("Your name: ");
    console.log("Hello, " + name.trim());
  } finally {
    input.close();
  }
}
main();
~~~

The example is intentionally small. Place reusable behavior in a function and separate input collection from computation. This makes the code easier to test and change.

## Another practical example

In a real command-line or service program, validate the input, use the feature for one clear purpose, and return or display a result that the caller can understand. Add a test for the normal case and a boundary case.

## Solved questions

1. **What problem does this topic address?** The readline module reads input line by line and is useful for small interactive command-line tools.
2. **What should you do with invalid input?** Validate it and return a deliberate message or error.
3. **How can you keep this code maintainable?** Use clear names, small functions, and tests for expected behavior.

## Exercises with solved answers

### Exercise 1

Ask for an age and reject non-integer input.

**Solution:** Read the answer as text, convert with Number, check Number.isInteger and a sensible range, then print a validation message for invalid input.

### Exercise 2

Give one boundary case to test.

**Solution:** Test empty input, a missing value, an unexpected type, or cancellation, depending on the task.

## Coding challenge: Build a small utility

Build a prompt that repeatedly asks for a menu choice until the user enters 1, 2, or q.

**Solved solution:** Use a loop around question(), normalize whitespace, branch on the allowed choices, and close the interface in finally. Test unexpected input and end-of-input.

## Common mistakes

- Treating untrusted input as already valid.
- Forgetting cleanup when a resource or prompt is opened.
- Using clever syntax that makes control flow harder to understand.

## Key takeaways

- Use the feature for a specific, clear purpose.
- Validate boundaries and handle errors intentionally.
- Keep examples testable and readable.

| Previous: [Chapter 034 - Use the util Module](./034-use-the-util-module.md) | [Course home](../README.md) | Next: [Chapter 036 - Use Modern JavaScript Features](./036-use-modern-javascript-features.md) |


## References

- [Readline API](https://nodejs.org/api/readline.html)

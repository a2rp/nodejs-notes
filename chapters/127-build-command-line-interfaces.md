# Chapter 127 - Build Command Line Interfaces

| Previous: [Chapter 126 - Read HTTP Messages](./126-read-http-messages.md) | [Course home](../README.md) | Next: [Chapter 128 - Choose a Node.js Coding Workspace](./128-choose-a-nodejs-coding-workspace.md) |

**Section:** API reference  
**Prerequisites:** Node.js basics, terminal use, and JavaScript functions  
**Core idea:** A readline Interface connects input and output streams so a program can ask questions and process terminal input.

## How to use it

An Interface can read lines, ask questions, and emit close events. Keep one interface per interactive session, validate answers, and close it in finally. For non-interactive input such as a pipe, handle end-of-input and avoid prompting forever.

## Example

~~~js
const readline = require("node:readline/promises");
const { stdin, stdout } = require("node:process");

async function askName() {
  const rl = readline.createInterface({ input: stdin, output: stdout });
  try {
    const answer = await rl.question("Name: ");
    return answer.trim();
  } finally {
    rl.close();
  }
}
~~~

Keep the project small while learning. Run each example locally, read the full error when something fails, and verify that your current working directory and runtime configuration are correct.

## A second practical pattern

Separate one-time setup from repeated behavior. Use named functions for operations, add expected error handling, and write down how to run the example so another learner can reproduce it.

## Solved questions

1. **What is the main purpose?** A readline Interface connects input and output streams so a program can ask questions and process terminal input.
2. **What should a beginner verify first?** Confirm the runtime, configuration, input, and expected result.
3. **How should mistakes be handled?** Reduce the problem to a small reproduction, inspect the error, fix the cause, and rerun the check.

## Exercises with solved answers

### Exercise 1

Why close the readline interface?

**Solution:** It releases the input/output resources and lets the process exit when appropriate.

### Exercise 2

Name one useful check before finishing.

**Solution:** Run the example from a fresh terminal and confirm normal and failure behavior.

## Coding challenge: Apply the chapter

Create a CLI that asks for a task title and refuses an empty answer.

**Solved solution:** Open an interface, ask once or loop until trimmed input is non-empty, then close in finally and pass the validated string to the task function.

## Common mistakes

- Running commands in the wrong folder.
- Forgetting resource cleanup or a not-found path.
- Treating quiz answers as a substitute for building and testing.
- Skipping explanation of why a result is correct.

## Key takeaways

- Keep steps reproducible.
- Run and inspect examples, not just read them.
- Explain and test every answer.

| Previous: [Chapter 126 - Read HTTP Messages](./126-read-http-messages.md) | [Course home](../README.md) | Next: [Chapter 128 - Choose a Node.js Coding Workspace](./128-choose-a-nodejs-coding-workspace.md) |


## References

- [Commander.js documentation](https://github.com/tj/commander.js)

# Chapter 128 - Choose a Node.js Coding Workspace

| Previous: [Chapter 127 - Build Command Line Interfaces](./127-build-command-line-interfaces.md) | [Course home](../README.md) | Next: [Chapter 129 - Create a Node.js Server](./129-create-a-nodejs-server.md) |

**Section:** Tools and resources  
**Prerequisites:** Node.js basics, terminal use, and JavaScript functions  
**Core idea:** A good coding workspace makes it easy to edit files, run Node.js, inspect output, and reproduce project setup.

## How to use it

A local workspace gives direct access to the installed runtime, terminal, file tree, package manager, and debugger. Keep code in a project folder with a package manifest and lockfile when dependencies exist. Use version control and a repeatable setup so the project can be opened on another machine.

## Example

~~~js
node --version
npm --version
mkdir hello-node
cd hello-node
npm init -y
node -e "console.log('Workspace ready')"
npm run
~~~

Keep the project small while learning. Run each example locally, read the full error when something fails, and verify that your current working directory and runtime configuration are correct.

## A second practical pattern

Separate one-time setup from repeated behavior. Use named functions for operations, add expected error handling, and write down how to run the example so another learner can reproduce it.

## Solved questions

1. **What is the main purpose?** A good coding workspace makes it easy to edit files, run Node.js, inspect output, and reproduce project setup.
2. **What should a beginner verify first?** Confirm the runtime, configuration, input, and expected result.
3. **How should mistakes be handled?** Reduce the problem to a small reproduction, inspect the error, fix the cause, and rerun the check.

## Exercises with solved answers

### Exercise 1

What should you verify before starting a project?

**Solution:** Check Node and npm versions, current folder, package configuration, and available run/test commands.

### Exercise 2

Name one useful check before finishing.

**Solution:** Run the example from a fresh terminal and confirm normal and failure behavior.

## Coding challenge: Apply the chapter

Create a reproducible starter workspace for a small script.

**Solved solution:** Initialize a project, add a clear start script, write one source file, run it from the terminal, add a test, and document the required runtime version without machine-specific paths.

## Common mistakes

- Running commands in the wrong folder.
- Forgetting resource cleanup or a not-found path.
- Treating quiz answers as a substitute for building and testing.
- Skipping explanation of why a result is correct.

## Key takeaways

- Keep steps reproducible.
- Run and inspect examples, not just read them.
- Explain and test every answer.

| Previous: [Chapter 127 - Build Command Line Interfaces](./127-build-command-line-interfaces.md) | [Course home](../README.md) | Next: [Chapter 129 - Create a Node.js Server](./129-create-a-nodejs-server.md) |


## References

- [Visual Studio Code Node.js debugging](https://code.visualstudio.com/docs/nodejs/nodejs-debugging)

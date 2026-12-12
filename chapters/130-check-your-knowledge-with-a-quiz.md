# Chapter 130 - Check Your Knowledge with a Quiz

| Previous: [Chapter 129 - Create a Node.js Server](./129-create-a-nodejs-server.md) | [Course home](../README.md) | Next: [Chapter 131 - Practice with Solved Exercises](./131-practice-with-solved-exercises.md) |

**Section:** Review and assessment  
**Prerequisites:** Node.js basics, terminal use, and JavaScript functions  
**Core idea:** A quiz helps find gaps, but learning improves when every answer is explained and retried in code.

## How to use it

Use questions to recall concepts without looking at notes. Explain why an answer is correct, write a small experiment, and revisit wrong answers after studying the relevant chapter. Do not treat memorization as proof that you can build or debug a program.

## Example

~~~js
// Predict the result:
const value = Promise.resolve(2)
  .then(number => number + 3);
value.then(console.log);
// Answer: 5
~~~

Keep the project small while learning. Run each example locally, read the full error when something fails, and verify that your current working directory and runtime configuration are correct.

## A second practical pattern

Separate one-time setup from repeated behavior. Use named functions for operations, add expected error handling, and write down how to run the example so another learner can reproduce it.

## Solved questions

1. **What is the main purpose?** A quiz helps find gaps, but learning improves when every answer is explained and retried in code.
2. **What should a beginner verify first?** Confirm the runtime, configuration, input, and expected result.
3. **How should mistakes be handled?** Reduce the problem to a small reproduction, inspect the error, fix the cause, and rerun the check.

## Exercises with solved answers

### Exercise 1

What is the result of the promise chain in the example?

**Solution:** 5, because the first handler returns 2 + 3 and the next promise fulfills with 5.

### Exercise 2

Name one useful check before finishing.

**Solution:** Run the example from a fresh terminal and confirm normal and failure behavior.

## Coding challenge: Apply the chapter

Create a 10-question review spanning modules, HTTP, promises, databases, tests, and security.

**Solved solution:** Write one scenario per topic, include a concise answer with reasoning, then implement or predict one code example for every question. Revisit missed concepts and retest without notes.

## Common mistakes

- Running commands in the wrong folder.
- Forgetting resource cleanup or a not-found path.
- Treating quiz answers as a substitute for building and testing.
- Skipping explanation of why a result is correct.

## Key takeaways

- Keep steps reproducible.
- Run and inspect examples, not just read them.
- Explain and test every answer.

| Previous: [Chapter 129 - Create a Node.js Server](./129-create-a-nodejs-server.md) | [Course home](../README.md) | Next: [Chapter 131 - Practice with Solved Exercises](./131-practice-with-solved-exercises.md) |


## References

- [Node.js learning resources](https://nodejs.org/en/learn)

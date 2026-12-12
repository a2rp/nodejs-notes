# Chapter 131 - Practice with Solved Exercises

| Previous: [Chapter 130 - Check Your Knowledge with a Quiz](./130-check-your-knowledge-with-a-quiz.md) | [Course home](../README.md) | Next: [Chapter 132 - Solve Node.js Practice Problems](./132-solve-nodejs-practice-problems.md) |

**Section:** Practice  
**Prerequisites:** Core Node.js and the related chapters in this course  
**Core idea:** Small solved exercises turn concepts into repeatable programming skills.

## How to practice

Try each problem before reading its solution. State assumptions, write the smallest function that solves the requirement, and test ordinary, boundary, and invalid inputs. Prefer readable code and explicit behavior over clever one-liners.

## Example

~~~js
function summarize(numbers) {
  if (!Array.isArray(numbers)) throw new TypeError("Expected an array");
  if (numbers.length === 0) return { count: 0, total: 0, average: null };

  const total = numbers.reduce((sum, value) => sum + value, 0);
  return { count: numbers.length, total, average: total / numbers.length };
}

console.log(summarize([4, 6, 10]));
~~~

Run the example, predict its output, change one input, and explain how the behavior changes. Add tests before you extend the code.

## A second practical pattern

Write down requirements and edge cases first. Keep I/O at the boundary, make the core transformation a function, and handle failures deliberately. Review the result for input validation, resource limits, and clear output.

## Solved questions

1. **What is this chapter designed to develop?** Small solved exercises turn concepts into repeatable programming skills.
2. **What is a useful learning loop?** Read a concept, run an example, solve a new problem, test it, and explain the result.
3. **How do you build confidence?** Recreate behavior independently and verify both success and failure cases.

## Exercises with solved answers

### Exercise 1

For [4, 6, 10], calculate count, total, and average.

**Solution:** count is 3, total is 20, average is 20 / 3, approximately 6.67.

### Exercise 2

Name one edge case.

**Solution:** Empty input, malformed data, an unavailable file, invalid configuration, or a rejected asynchronous operation are all useful cases, depending on the task.

## Coding challenge: Build a complete practice task

Write a function that groups words by their first lowercase letter.

**Solved solution:** Normalize each word with trim and lowercase, skip empty words, use an object or Map keyed by the first character, and append words to each group. Test uppercase, empty strings, and non-ASCII input.

## Common mistakes

- Reading solutions before attempting the problem.
- Testing only one ordinary input.
- Copying code without explaining its assumptions.
- Skipping review after an error.

## Key takeaways

- Practice by building, testing, and explaining.
- Include boundary and failure cases.
- Revisit mistakes until you can solve a variation independently.

| Previous: [Chapter 130 - Check Your Knowledge with a Quiz](./130-check-your-knowledge-with-a-quiz.md) | [Course home](../README.md) | Next: [Chapter 132 - Solve Node.js Practice Problems](./132-solve-nodejs-practice-problems.md) |


## References

- [Node.js learning resources](https://nodejs.org/en/learn)

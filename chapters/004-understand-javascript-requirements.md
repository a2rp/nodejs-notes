# Chapter 004 - Understand JavaScript Requirements

| Previous: [Chapter 003](./003-set-up-nodejs.md) | [Course home](../README.md) | Next: [Chapter 005 - Compare Node.js and the Browser](./005-compare-node-and-the-browser.md) |

**Section:** Foundations  
**Prerequisites:** Basic JavaScript syntax  
**Core idea:** Node programs use JavaScript language features such as const, let, functions, objects, arrays, promises, and modules. The language and the Node runtime APIs are separate layers.

## Language features you will use

~~~js
const prices = [12, 18, 25];
const doubled = prices.map(price => price * 2);
console.log(doubled);
~~~

Bindings declared with const cannot be reassigned, but objects and arrays can still be mutated. Use let for bindings that must be reassigned.

~~~js
let attempts = 0;
attempts += 1;
console.log(attempts);
~~~

## Functions and asynchronous code

~~~js
async function getLabel() {
  return "ready";
}

getLabel().then(console.log);
~~~

Node APIs often return promises or use callbacks because file and network work can finish later.

## Language versus runtime

~~~js
// JavaScript language feature:
const total = [2, 3, 4].reduce((sum, value) => sum + value, 0);

// Node runtime API:
console.log(process.cwd());
~~~

## Quick questions with solved answers

1. **Does const freeze an object?** No; it prevents reassignment of the binding.
2. **What is a Promise useful for?** Representing a result that may be available later.
3. **Is process.cwd() part of core JavaScript?** No; it is supplied by Node.

## Exercises with solved answers

### Exercise 1: Transform values

Double each number in an array.

**Solution:**

~~~js
const doubled = [3, 5, 7].map(value => value * 2);
console.log(doubled);
~~~

### Exercise 2: Use a reassigned variable

**Solution:**

~~~js
let total = 0;
total += 4;
total += 6;
console.log(total);
~~~

## Coding challenge: Summarize a list

Return the count and sum of a numeric array.

**Solved solution:**

~~~js
const values = [4, 8, 10];
const summary = {
  count: values.length,
  sum: values.reduce((sum, value) => sum + value, 0)
};
console.log(summary);
~~~

## Common mistakes

- Treating runtime APIs as JavaScript language features.
- Using var without a reason in new code.
- Forgetting that asynchronous work may finish after the current statement.

## Key takeaways

- Learn modern JavaScript syntax alongside Node.
- Use promises and async functions for asynchronous results.
- Know which features come from the language and which come from Node.

| Previous: [Chapter 003](./003-set-up-nodejs.md) | [Course home](../README.md) | Next: [Chapter 005 - Compare Node.js and the Browser](./005-compare-node-and-the-browser.md) |


## References

- [JavaScript guide](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide)

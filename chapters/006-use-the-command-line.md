# Chapter 006 - Use the Command Line

| Previous: [Chapter 005](./005-compare-node-and-the-browser.md) | [Course home](../README.md) | Next: [Chapter 007 - Understand V8](./007-understand-v8.md) |

**Section:** Foundations  
**Prerequisites:** Chapters 002-003  
**Core idea:** Node programs can receive command-line arguments, print output, and return an exit status. Validate inputs because command-line values arrive as strings.

## Read command-line arguments

process.argv contains the Node executable path, the script path, and then user-provided arguments.

~~~js
const name = process.argv[2] || "Guest";
console.log("Hello, " + name);
~~~

Run it with:

~~~sh
node greet.js Asha
~~~

Use slice(2) to read all user arguments:

~~~js
const argumentsFromUser = process.argv.slice(2);
console.log(argumentsFromUser);
~~~

## Parse and validate numbers

~~~js
const rawValue = process.argv[2];
const value = Number(rawValue);

if (!Number.isFinite(value)) {
  console.error("Provide a valid number");
  process.exitCode = 1;
} else {
  console.log(value * 2);
}
~~~

Setting process.exitCode allows normal cleanup to finish while returning a failure status to the shell.

## Quick questions with solved answers

1. **Where is the first user argument?** At index 2 of process.argv.
2. **What type is an argument initially?** A string.
3. **How can a script indicate failure?** Set process.exitCode to a nonzero number.

## Exercises with solved answers

### Exercise 1: Add two arguments

**Solution:**

~~~js
const first = Number(process.argv[2]);
const second = Number(process.argv[3]);
console.log(first + second);
~~~

### Exercise 2: Print every supplied argument

**Solution:**

~~~js
for (const argument of process.argv.slice(2)) {
  console.log(argument);
}
~~~

## Coding challenge: Count words from the command line

Join the user arguments and print a whitespace-separated word count.

**Solved solution:**

~~~js
const text = process.argv.slice(2).join(" ").trim();
const words = text ? text.split(/\s+/) : [];
console.log(words.length);
~~~

Try it with:

~~~sh
node count-words.js learn Node today
~~~

## Common mistakes

- Reading index 0 as the first user argument.
- Assuming strings automatically become numbers.
- Printing an error without returning a failing exit status.
- Forgetting that the shell may interpret spaces and quotes.

## Key takeaways

- Read user arguments from process.argv.slice(2).
- Parse and validate values before calculations.
- Use process.exitCode for a meaningful command result.

| Previous: [Chapter 005](./005-compare-node-and-the-browser.md) | [Course home](../README.md) | Next: [Chapter 007 - Understand V8](./007-understand-v8.md) |


## References

- [Node.js command-line options](https://nodejs.org/api/cli.html)

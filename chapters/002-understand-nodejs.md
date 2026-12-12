# Chapter 002 - Understand Node.js

| Previous: [Chapter 001 - Follow the Node.js Learning Roadmap](./001-follow-the-nodejs-learning-roadmap.md) | [Course home](../README.md) | Next: [Chapter 003 - Set Up Node.js](./003-set-up-nodejs.md) |

**Section:** Foundations  
**Prerequisites:** Chapter 001 and basic JavaScript  
**Core idea:** Node.js is a JavaScript runtime that adds APIs for server-side and command-line work. It can read files, use networking, create processes, and run asynchronous I/O without a browser DOM.

## What Node.js does

JavaScript is the language; Node.js supplies an environment to execute it outside a browser. A Node program can process command-line input, access files, communicate over a network, and build server applications.

~~~js
console.log("JavaScript running in Node");
console.log("Node version:", process.version);
console.log("Executable:", process.execPath);
~~~

The process global describes the current running program. It is different from browser globals such as window and document.

## A small command-line program

~~~js
const name = process.argv[2] || "learner";
console.log("Welcome, " + name + "!");
~~~

Run it with node welcome.js Asha. The command-line argument is available at index 2 because the first two entries identify Node and the script.

## Node is not a framework

Node.js provides the runtime and core APIs. A framework such as Express adds conventions and helpers for building web applications. Learning the runtime first makes framework behavior easier to understand.

## Quick questions with solved answers

1. **Is Node.js a programming language?** No; it is a runtime for JavaScript.
2. **Does Node.js provide browser DOM globals by default?** No; browser page APIs are not available in a normal Node process.
3. **Name two tasks Node can do.** Read files and create network servers.

## Exercises with solved answers

### Exercise 1: Print runtime details

Print the platform and Node version.

**Solution:**

~~~js
console.log(process.platform, process.version);
~~~

### Exercise 2: Provide a fallback argument

Print a name from the first user argument, or use the word Guest.

**Solution:**

~~~js
const name = process.argv[2] || "Guest";
console.log("Hello, " + name);
~~~

## Coding challenge: Build a runtime greeting

Print the Node version and greet a name passed on the command line. Use a default name when there is no argument.

**Solved solution:**

~~~js
const name = process.argv[2] || "Node learner";
console.log("Running on " + process.version);
console.log("Hello, " + name + "!");
~~~

## Common mistakes

- Calling Node.js a programming language rather than a runtime.
- Expecting browser page APIs to exist in a normal Node process.
- Treating every command-line argument as trusted or correctly typed.

## Key takeaways

- Node.js runs JavaScript outside the browser and exposes runtime APIs.
- The language is JavaScript; Node provides the execution environment.
- A web framework is an additional layer built on top of Node.js.

| Previous: [Chapter 001 - Follow the Node.js Learning Roadmap](./001-follow-the-nodejs-learning-roadmap.md) | [Course home](../README.md) | Next: [Chapter 003 - Set Up Node.js](./003-set-up-nodejs.md) |


## References

- [About Node.js](https://nodejs.org/en/learn/getting-started/introduction-to-nodejs)

# Chapter 010 - Run Asynchronous Work

| Previous: [Chapter 009 - ](./009-follow-the-event-loop.md) | [Course home](../README.md) | Next: [Chapter 011 - Use Promises](./011-use-promises.md) |

**Section:** Asynchronous JavaScript  
**Prerequisites:** Chapters 008-009  
**Core idea:** Asynchronous operations let a program start work and respond when it completes instead of blocking while waiting. Node APIs may expose callbacks, promises, or streams.

## Callback-style work

~~~js
const fs = require("node:fs");

fs.readFile("message.txt", "utf8", (error, text) => {
  if (error) {
    console.error("Could not read:", error.message);
    return;
  }
  console.log(text);
});
~~~

The callback receives an error first, followed by the result on success. Always handle the error branch.

## Promise-style work

~~~js
const fs = require("node:fs/promises");

fs.readFile("message.txt", "utf8")
  .then(text => console.log(text))
  .catch(error => console.error(error.message));
~~~

Both forms avoid blocking the main JavaScript thread while the file is read.

## Avoid synchronous work in servers

~~~js
const fs = require("node:fs");
const text = fs.readFileSync("message.txt", "utf8");
console.log(text);
~~~

Synchronous APIs can be reasonable during startup scripts, small command-line tools, or one-time initialization. In a server request path they pause other JavaScript work.

## Quick questions with solved answers

1. **Why use async I/O?** The program can process other work while the operation waits.
2. **What is the first callback argument in Node-style callbacks?** An error, or null when successful.
3. **Is synchronous file access always wrong?** No, but avoid it in latency-sensitive request handling.

## Exercises with solved answers

### Exercise 1: Add callback error handling

**Solution:**

~~~js
fs.readFile("config.json", "utf8", (error, text) => {
  if (error) return console.error(error.message);
  console.log(text);
});
~~~

### Exercise 2: Convert a result to a promise chain

**Solution:**

~~~js
fs.promises.readFile("config.json", "utf8")
  .then(console.log)
  .catch(error => console.error(error.message));
~~~

## Coding challenge: Read a file without blocking

Read a filename provided on the command line, print its contents, and return a failure code if it cannot be read.

**Solved solution:**

~~~js
const fsPromises = require("node:fs/promises");
const filename = process.argv[2];

if (!filename) {
  console.error("Usage: node read-file.js <filename>");
  process.exitCode = 1;
} else {
  fsPromises.readFile(filename, "utf8")
    .then(console.log)
    .catch(error => {
      console.error(error.message);
      process.exitCode = 1;
    });
}
~~~

## Common mistakes

- Forgetting the error-first callback convention.
- Starting asynchronous work but not waiting for or handling its result.
- Using synchronous work in a high-traffic handler without understanding the delay.

## Key takeaways

- Async APIs keep the JavaScript thread available while I/O waits.
- Handle success and failure explicitly.
- Choose callback, promise, or stream APIs based on the operation and codebase.

| Previous: [Chapter 009 - ](./009-follow-the-event-loop.md) | [Course home](../README.md) | Next: [Chapter 011 - Use Promises](./011-use-promises.md) |


## References

- [Asynchronous work in Node.js](https://nodejs.org/en/learn/asynchronous-work)

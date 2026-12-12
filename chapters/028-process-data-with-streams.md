# Chapter 028 - Process Data with Streams

| Previous: [Chapter 027 - Work with Events](./027-work-with-events.md) | [Course home](../README.md) | Next: [Chapter 029 - Work with Buffers](./029-work-with-buffers.md) |

**Section:** Core modules  
**Prerequisites:** JavaScript functions, objects, and basic error handling  
**Core idea:** Streams process data piece by piece, helping applications handle large inputs without loading everything into memory.

## How it works

Readable streams provide chunks; writable streams consume chunks. pipeline connects stages and propagates errors while cleaning up. Respect backpressure: a fast producer must pause when a destination cannot accept data yet.

## Example: use the built-in API

~~~js
const fs = require("node:fs");
const { pipeline } = require("node:stream/promises");

async function copy(source, destination) {
  await pipeline(
    fs.createReadStream(source),
    fs.createWriteStream(destination)
  );
}

copy("large.log", "large-copy.log").catch(console.error);
~~~

Keep the operation in a function so it can be reused and tested. Check the official behavior of each option in the runtime documentation available with your installed version; do not guess at edge cases.

## Another practical pattern

A useful second step is to validate input, perform one focused operation, and return a plain value. Let the caller decide whether to print, store, or send that result. This makes code easier to reuse and test.

## Solved questions

1. **What does this module help a program do?** Streams process data piece by piece, helping applications handle large inputs without loading everything into memory.
2. **What is a good reason to wrap the operation in a function?** It makes behavior reusable, easier to test, and easier to give clear inputs and outputs.
3. **What should happen when the operation fails?** The error should reach a caller that can respond appropriately; do not hide it.

## Exercises with solved answers

### Exercise 1

Why is a stream useful for a huge file?

**Solution:** It handles bounded chunks instead of keeping the entire file in memory.

### Exercise 2

Name one edge case to test.

**Solution:** Test empty or malformed input, an unavailable resource, or a listener/consumer failure, depending on the operation.

## Coding challenge: Build a small utility

Copy a large file using a read stream and write stream.

**Solved solution:** Connect createReadStream and createWriteStream with pipeline from node:stream/promises and catch failures at the call site.

## Common mistakes

- Assuming a machine, input, or event is always available.
- Ignoring failure and cleanup paths.
- Building unbounded work that can consume too much memory.

## Key takeaways

- Use built-in modules for focused, well-defined tasks.
- Validate inputs and handle failures explicitly.
- Prefer reusable functions and test normal and edge cases.

| Previous: [Chapter 027 - Work with Events](./027-work-with-events.md) | [Course home](../README.md) | Next: [Chapter 029 - Work with Buffers](./029-work-with-buffers.md) |


## References

- [Streams API](https://nodejs.org/api/stream.html)

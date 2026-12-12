# Chapter 120 - Read File Streams

| Previous: [Chapter 119 - Use Network Sockets](./119-use-network-sockets.md) | [Course home](../README.md) | Next: [Chapter 121 - Write File Streams](./121-write-file-streams.md) |

**Section:** API reference  
**Prerequisites:** Event-driven Node.js and streams  
**Core idea:** A file read stream emits chunks from a file instead of loading the entire file into memory.

## API purpose

Chunks are not necessarily complete lines or records. Use a line parser or transform when record boundaries matter. Prefer pipeline when piping into another stream because it forwards errors and coordinates cleanup.

## Example

~~~js
const fs = require("node:fs");

const stream = fs.createReadStream("events.log", { encoding: "utf8" });
stream.on("data", chunk => console.log("Chunk length:", chunk.length));
stream.on("end", () => console.log("Finished"));
stream.on("error", error => console.error(error.message));
~~~

Event emitters and streams have lifecycles. Attach listeners before the operation can fail, consume or close them intentionally, and avoid relying on chunk boundaries as message boundaries.

## A second practical pattern

Use pipeline for stream-to-stream transfers. For request/response or socket code, define timeouts, error behavior, and a cleanup path before adding application logic.

## Solved questions

1. **What does this API represent?** A file read stream emits chunks from a file instead of loading the entire file into memory.
2. **What event or condition signals completion?** The readable stream emits end after all data is consumed.
3. **What should happen on error?** Report or propagate it and clean up the resource.

## Exercises with solved answers

### Exercise 1

Can one read chunk always represent one complete line?

**Solution:** No. A line can span chunks, and one chunk can contain many lines.

### Exercise 2

Name one edge case.

**Solution:** A missing file, partial message, backpressure, client disconnect, timeout, or shutdown while work is active.

## Coding challenge: Use this API safely

Count lines in a large file without reading the whole file at once.

**Solved solution:** Use a read stream with a line-splitting transform or maintain a carry buffer across chunks, count delimiters, then count a final unterminated line. Handle stream errors.

## Common mistakes

- Assuming chunks align with records.
- Ignoring backpressure or errors.
- Leaving sockets or servers open after completion.
- Forgetting a timeout and cleanup path.

## Key takeaways

- Understand the lifecycle events for each API.
- Handle errors and backpressure.
- Close resources predictably.

| Previous: [Chapter 119 - Use Network Sockets](./119-use-network-sockets.md) | [Course home](../README.md) | Next: [Chapter 121 - Write File Streams](./121-write-file-streams.md) |


## References

- [File system streams](https://nodejs.org/api/fs.html)

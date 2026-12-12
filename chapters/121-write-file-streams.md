# Chapter 121 - Write File Streams

| Previous: [Chapter 120 - Read File Streams](./120-read-file-streams.md) | [Course home](../README.md) | Next: [Chapter 122 - Handle HTTP Servers](./122-handle-http-servers.md) |

**Section:** API reference  
**Prerequisites:** Event-driven Node.js and streams  
**Core idea:** A file write stream writes data incrementally and signals completion through events or callbacks.

## API purpose

The finish event means data has been flushed to the stream layer, while durable disk guarantees may require additional handling. Respect backpressure when repeatedly writing: if write returns false, wait for drain. Choose append, truncate, or exclusive-create flags intentionally.

## Example

~~~js
const fs = require("node:fs");

const output = fs.createWriteStream("report.txt", { flags: "wx" });
output.on("error", error => console.error(error.message));
output.end("Report complete\n", () => console.log("Write finished"));
~~~

Event emitters and streams have lifecycles. Attach listeners before the operation can fail, consume or close them intentionally, and avoid relying on chunk boundaries as message boundaries.

## A second practical pattern

Use pipeline for stream-to-stream transfers. For request/response or socket code, define timeouts, error behavior, and a cleanup path before adding application logic.

## Solved questions

1. **What does this API represent?** A file write stream writes data incrementally and signals completion through events or callbacks.
2. **What event or condition signals completion?** The writable stream emits finish after end and pending writes complete.
3. **What should happen on error?** Report or propagate it and clean up the resource.

## Exercises with solved answers

### Exercise 1

What should code do when write returns false?

**Solution:** Pause producing data and wait for the drain event before continuing.

### Exercise 2

Name one edge case.

**Solution:** A missing file, partial message, backpressure, client disconnect, timeout, or shutdown while work is active.

## Coding challenge: Use this API safely

Copy a readable source to a destination while respecting backpressure.

**Solved solution:** Use pipeline with createReadStream and createWriteStream; it manages backpressure and propagates errors.

## Common mistakes

- Assuming chunks align with records.
- Ignoring backpressure or errors.
- Leaving sockets or servers open after completion.
- Forgetting a timeout and cleanup path.

## Key takeaways

- Understand the lifecycle events for each API.
- Handle errors and backpressure.
- Close resources predictably.

| Previous: [Chapter 120 - Read File Streams](./120-read-file-streams.md) | [Course home](../README.md) | Next: [Chapter 122 - Handle HTTP Servers](./122-handle-http-servers.md) |


## References

- [File system streams](https://nodejs.org/api/fs.html)

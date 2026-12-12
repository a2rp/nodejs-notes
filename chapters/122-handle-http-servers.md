# Chapter 122 - Handle HTTP Servers

| Previous: [Chapter 121 - Write File Streams](./121-write-file-streams.md) | [Course home](../README.md) | Next: [Chapter 123 - Reuse Connections with HTTP Agents](./123-reuse-connections-with-http-agents.md) |

**Section:** API reference  
**Prerequisites:** Event-driven Node.js and streams  
**Core idea:** An HTTP server handles incoming requests and exposes lifecycle events for listening, errors, and shutdown.

## API purpose

Keep request handlers responsive and always finish or deliberately close responses. Set appropriate header and request timeouts for the deployment. During shutdown, stop accepting new connections, allow in-flight work to drain, and then close dependent resources.

## Example

~~~js
const http = require("node:http");

const server = http.createServer((req, res) => {
  res.writeHead(200, { "content-type": "text/plain" });
  res.end("ok");
});

server.on("error", console.error);
server.listen(3000);

~~~

Event emitters and streams have lifecycles. Attach listeners before the operation can fail, consume or close them intentionally, and avoid relying on chunk boundaries as message boundaries.

## A second practical pattern

Use pipeline for stream-to-stream transfers. For request/response or socket code, define timeouts, error behavior, and a cleanup path before adding application logic.

## Solved questions

1. **What does this API represent?** An HTTP server handles incoming requests and exposes lifecycle events for listening, errors, and shutdown.
2. **What event or condition signals completion?** The server emits close after it stops accepting connections and existing connections close.
3. **What should happen on error?** Report or propagate it and clean up the resource.

## Exercises with solved answers

### Exercise 1

What should graceful shutdown do first?

**Solution:** Stop accepting new connections, then allow current requests a bounded period to finish.

### Exercise 2

Name one edge case.

**Solution:** A missing file, partial message, backpressure, client disconnect, timeout, or shutdown while work is active.

## Coding challenge: Use this API safely

Implement a SIGTERM shutdown path for an HTTP server.

**Solved solution:** On SIGTERM, call server.close, start a bounded fallback timer, close the database pool after the server drains, clear the timer, and set an appropriate exit status if shutdown fails.

## Common mistakes

- Assuming chunks align with records.
- Ignoring backpressure or errors.
- Leaving sockets or servers open after completion.
- Forgetting a timeout and cleanup path.

## Key takeaways

- Understand the lifecycle events for each API.
- Handle errors and backpressure.
- Close resources predictably.

| Previous: [Chapter 121 - Write File Streams](./121-write-file-streams.md) | [Course home](../README.md) | Next: [Chapter 123 - Reuse Connections with HTTP Agents](./123-reuse-connections-with-http-agents.md) |


## References

- [HTTP API](https://nodejs.org/api/http.html)

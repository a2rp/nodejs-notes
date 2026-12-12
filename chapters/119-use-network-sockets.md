# Chapter 119 - Use Network Sockets

| Previous: [Chapter 118 - Verify Signed Data](./118-verify-signed-data.md) | [Course home](../README.md) | Next: [Chapter 120 - Read File Streams](./120-read-file-streams.md) |

**Section:** API reference  
**Prerequisites:** Event-driven Node.js and streams  
**Core idea:** A socket represents one endpoint of a network connection and exposes data, close, and error events.

## API purpose

A socket is a stream of bytes. Define protocol framing, handle partial messages, set timeouts, and close resources. For TLS sockets, verify the peer certificate and hostname. Treat all bytes from the network as untrusted input.

## Example

~~~js
const net = require("node:net");

const socket = net.createConnection({ host: "127.0.0.1", port: 4040 });
socket.setEncoding("utf8");
socket.on("connect", () => socket.write("PING\n"));
socket.on("data", data => console.log("Reply:", data.trim()));
socket.on("error", error => console.error(error.message));
socket.on("close", () => console.log("Socket closed"));
~~~

Event emitters and streams have lifecycles. Attach listeners before the operation can fail, consume or close them intentionally, and avoid relying on chunk boundaries as message boundaries.

## A second practical pattern

Use pipeline for stream-to-stream transfers. For request/response or socket code, define timeouts, error behavior, and a cleanup path before adding application logic.

## Solved questions

1. **What does this API represent?** A socket represents one endpoint of a network connection and exposes data, close, and error events.
2. **What event or condition signals completion?** A protocol-specific complete message or a close event.
3. **What should happen on error?** Report or propagate it and clean up the resource.

## Exercises with solved answers

### Exercise 1

Why should a socket have an error and close handler?

**Solution:** Connections can fail or close unexpectedly; handling those events prevents unobserved failures and allows cleanup.

### Exercise 2

Name one edge case.

**Solution:** A missing file, partial message, backpressure, client disconnect, timeout, or shutdown while work is active.

## Coding challenge: Use this API safely

Write a client that connects, sends one line, waits for a reply, then closes.

**Solved solution:** Open the connection, accumulate bytes until the protocol's complete response delimiter appears, handle timeout and errors, then call end or destroy in cleanup.

## Common mistakes

- Assuming chunks align with records.
- Ignoring backpressure or errors.
- Leaving sockets or servers open after completion.
- Forgetting a timeout and cleanup path.

## Key takeaways

- Understand the lifecycle events for each API.
- Handle errors and backpressure.
- Close resources predictably.

| Previous: [Chapter 118 - Verify Signed Data](./118-verify-signed-data.md) | [Course home](../README.md) | Next: [Chapter 120 - Read File Streams](./120-read-file-streams.md) |


## References

- [Net API](https://nodejs.org/api/net.html)

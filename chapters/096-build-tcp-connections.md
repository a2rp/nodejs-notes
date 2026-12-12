# Chapter 096 - Build TCP Connections

| Previous: [Chapter 095 - Configure TLS Connections](./095-configure-tls-connections.md) | [Course home](../README.md) | Next: [Chapter 097 - Compress Data with Zlib](./097-compress-data-with-zlib.md) |

**Section:** Networking  
**Prerequisites:** Streams, HTTP, and asynchronous error handling  
**Core idea:** The net module creates raw TCP servers and sockets for applications that need a custom stream protocol.

## How it works

TCP is a byte stream, not a message protocol. One data event may contain part of a message or several messages together. Define framing, maximum message size, timeouts, authentication, and connection cleanup before building an application protocol.

## Example

~~~js
const net = require("node:net");

const server = net.createServer(socket => {
  socket.setEncoding("utf8");
  socket.on("data", text => {
    socket.write("received " + text.length + " characters\n");
  });
  socket.on("error", error => console.error(error.message));
});

server.listen(4040, "127.0.0.1");
~~~

Before using this pattern in a service, define input limits, cleanup behavior, timeouts, and a safe failure response. Test it with the same class of data and deployment path expected in practice.

## A second practical pattern

Wrap the operation in a function that accepts explicit inputs. Keep secrets and protocol details in protected configuration. Add a test for normal input and for a connection or stream failure.

## Solved questions

1. **What does this topic provide?** The net module creates raw TCP servers and sockets for applications that need a custom stream protocol.
2. **What must be explicit for reliable behavior?** Framing or validation, timeouts, resource limits, and cleanup.
3. **How should the example be tested?** Exercise the normal path, invalid data, and a failed or closed resource.

## Exercises with solved answers

### Exercise 1

Why can one socket data event not be assumed to equal one message?

**Solution:** TCP delivers an ordered byte stream; chunk boundaries are not application message boundaries.

### Exercise 2

Name a limitation or risk.

**Solution:** CPU cost, untrusted data expansion, partial network messages, or missing cleanup, depending on the topic.

## Coding challenge: Add a robust feature

Design a newline-delimited command protocol with a maximum line length.

**Solved solution:** Buffer incoming chunks until newline, reject lines beyond a fixed cap, parse only complete lines, handle partial final input, and validate allowed commands.

## Common mistakes

- Disabling TLS verification to bypass a certificate error.
- Treating TCP chunk boundaries as message boundaries.
- Decompressing unbounded untrusted data.
- Mixing HTTP, business, and persistence logic in one handler.

## Key takeaways

- Keep low-level protocols bounded and explicitly framed.
- Use streams and pipeline for large data.
- Build complete services from testable layers with safe operations.

| Previous: [Chapter 095 - Configure TLS Connections](./095-configure-tls-connections.md) | [Course home](../README.md) | Next: [Chapter 097 - Compress Data with Zlib](./097-compress-data-with-zlib.md) |


## References

- [Net API](https://nodejs.org/api/net.html)

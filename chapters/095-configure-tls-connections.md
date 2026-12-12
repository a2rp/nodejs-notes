# Chapter 095 - Configure TLS Connections

| Previous: [Chapter 094 - Use the VM Module Carefully](./094-use-the-vm-module-carefully.md) | [Course home](../README.md) | Next: [Chapter 096 - Build TCP Connections](./096-build-tcp-connections.md) |

**Section:** Networking  
**Prerequisites:** Streams, HTTP, and asynchronous error handling  
**Core idea:** TLS protects data in transit and verifies the identity of the peer when configured correctly.

## How it works

Keep certificate verification enabled. Configure server name indication for the expected host, use trusted certificates, and never disable verification to make a connection error disappear. Define connection timeouts, error handling, and socket cleanup.

## Example

~~~js
const tls = require("node:tls");

const socket = tls.connect({
  host: "service.internal",
  port: 443,
  servername: "service.internal",
  rejectUnauthorized: true
}, () => {
  socket.write("GET /health HTTP/1.1\r\nHost: service.internal\r\nConnection: close\r\n\r\n");
});

socket.on("data", chunk => process.stdout.write(chunk));
socket.on("error", error => console.error(error.message));
~~~

Before using this pattern in a service, define input limits, cleanup behavior, timeouts, and a safe failure response. Test it with the same class of data and deployment path expected in practice.

## A second practical pattern

Wrap the operation in a function that accepts explicit inputs. Keep secrets and protocol details in protected configuration. Add a test for normal input and for a connection or stream failure.

## Solved questions

1. **What does this topic provide?** TLS protects data in transit and verifies the identity of the peer when configured correctly.
2. **What must be explicit for reliable behavior?** Framing or validation, timeouts, resource limits, and cleanup.
3. **How should the example be tested?** Exercise the normal path, invalid data, and a failed or closed resource.

## Exercises with solved answers

### Exercise 1

Should rejectUnauthorized be disabled in production?

**Solution:** No. That disables certificate identity verification and exposes the connection to interception.

### Exercise 2

Name a limitation or risk.

**Solution:** CPU cost, untrusted data expansion, partial network messages, or missing cleanup, depending on the topic.

## Coding challenge: Add a robust feature

Create a TLS client checklist for an internal service.

**Solved solution:** Verify hostname and certificate chain, retain rejection checks, set connection/read timeouts, protect credentials, handle errors, and test certificate renewal and failure.

## Common mistakes

- Disabling TLS verification to bypass a certificate error.
- Treating TCP chunk boundaries as message boundaries.
- Decompressing unbounded untrusted data.
- Mixing HTTP, business, and persistence logic in one handler.

## Key takeaways

- Keep low-level protocols bounded and explicitly framed.
- Use streams and pipeline for large data.
- Build complete services from testable layers with safe operations.

| Previous: [Chapter 094 - Use the VM Module Carefully](./094-use-the-vm-module-carefully.md) | [Course home](../README.md) | Next: [Chapter 096 - Build TCP Connections](./096-build-tcp-connections.md) |


## References

- [TLS API](https://nodejs.org/api/tls.html)

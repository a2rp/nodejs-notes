# Chapter 073 - Use WebSockets Directly

| Previous: [Chapter 072 - Add Realtime Events with Socket.IO](./072-add-realtime-events-with-socketio.md) | [Course home](../README.md) | Next: [Chapter 074 - Debug Node.js Applications](./074-debug-nodejs-applications.md) |

**Section:** Realtime communication  
**Prerequisites:** HTTP APIs, asynchronous JavaScript, and error handling  
**Core idea:** WebSockets maintain a persistent connection for messages in both directions after an HTTP upgrade.

## How it works

A WebSocket server needs connection lifecycle handling, authentication, message size limits, schema validation, heartbeat/idle policy, and origin checks where applicable. Define message types and error behavior. Scale-out requires a shared pub/sub or routing strategy.

## Example

~~~js
import { WebSocketServer } from "ws";

const wss = new WebSocketServer({ port: 8081 });

wss.on("connection", socket => {
  socket.on("message", data => {
    const message = data.toString();
    if (message.length > 1024) {
      socket.close(1009, "Message too large");
      return;
    }
    socket.send(JSON.stringify({ received: true }));
  });
});
~~~

Production code needs explicit authentication, authorization, limits, validation, and cleanup. Keep this example focused on the concept and build those controls before exposing it to real users.

## A second practical pattern

Write down the expected message or failure shape and test both sides of the connection. For debugging, preserve a safe reproduction and verify the fix with a regression check. For APIs, keep the schema and public contract smaller than internal data.

## Solved questions

1. **What is the main concept?** WebSockets maintain a persistent connection for messages in both directions after an HTTP upgrade.
2. **What should be validated?** Every request, event, message, and identity that crosses a trust boundary.
3. **How do you know a fix worked?** Repeat the original reproduction and run a regression test.

## Exercises with solved answers

### Exercise 1

Name two limits a WebSocket service should enforce.

**Solution:** Set message-size and rate limits; also consider connection caps and idle timeouts.

### Exercise 2

Name one failure or abuse case to test.

**Solution:** Test unauthenticated access, invalid payload, oversized input, disconnects, or intermittent dependency failure as appropriate.

## Coding challenge: Build a small verified feature

Design a typed chat message protocol.

**Solved solution:** Define message kinds such as join, chat, and error; validate each payload; authorize room membership; limit payload length; and send structured acknowledgements.

## Common mistakes

- Trusting a client because it is connected.
- Omitting limits on messages, queries, or connections.
- Debugging production through a publicly exposed inspector.
- Fixing symptoms without reproducing them.

## Key takeaways

- Treat all incoming data as untrusted.
- Apply authorization and resource limits.
- Reproduce, observe, fix, and verify.

| Previous: [Chapter 072 - Add Realtime Events with Socket.IO](./072-add-realtime-events-with-socketio.md) | [Course home](../README.md) | Next: [Chapter 074 - Debug Node.js Applications](./074-debug-nodejs-applications.md) |


## References

- [WebSocket API](https://developer.mozilla.org/en-US/docs/Web/API/WebSockets_API)

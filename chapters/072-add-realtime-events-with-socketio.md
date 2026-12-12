# Chapter 072 - Add Realtime Events with Socket.IO

| Previous: [Chapter 071 - Build a GraphQL API](./071-build-a-graphql-api.md) | [Course home](../README.md) | Next: [Chapter 073 - Use WebSockets Directly](./073-use-websockets-directly.md) |

**Section:** Realtime communication  
**Prerequisites:** HTTP APIs, asynchronous JavaScript, and error handling  
**Core idea:** Socket.IO provides event-based bidirectional communication with reconnection support and transport fallback.

## How it works

Treat socket events as untrusted input just like HTTP requests. Authenticate the connection, authorize room membership, validate every event payload, and avoid broadcasting secrets. Use acknowledgements or structured error events when the client needs confirmation.

## Example

~~~js
io.on("connection", socket => {
  socket.on("task:subscribe", taskId => {
    if (!isAllowed(socket.user, taskId)) return;
    socket.join("task:" + taskId);
  });
});

io.to("task:" + taskId).emit("task:updated", safeTask);
~~~

Production code needs explicit authentication, authorization, limits, validation, and cleanup. Keep this example focused on the concept and build those controls before exposing it to real users.

## A second practical pattern

Write down the expected message or failure shape and test both sides of the connection. For debugging, preserve a safe reproduction and verify the fix with a regression check. For APIs, keep the schema and public contract smaller than internal data.

## Solved questions

1. **What is the main concept?** Socket.IO provides event-based bidirectional communication with reconnection support and transport fallback.
2. **What should be validated?** Every request, event, message, and identity that crosses a trust boundary.
3. **How do you know a fix worked?** Repeat the original reproduction and run a regression test.

## Exercises with solved answers

### Exercise 1

Why must joining a room be authorized?

**Solution:** Otherwise a client could subscribe to private updates belonging to another user.

### Exercise 2

Name one failure or abuse case to test.

**Solution:** Test unauthenticated access, invalid payload, oversized input, disconnects, or intermittent dependency failure as appropriate.

## Coding challenge: Build a small verified feature

Implement a validated task:rename event with acknowledgement.

**Solved solution:** Validate the payload shape and title, confirm the socket user owns the task, update it, emit a safe result, and acknowledge success or a safe error.

## Common mistakes

- Trusting a client because it is connected.
- Omitting limits on messages, queries, or connections.
- Debugging production through a publicly exposed inspector.
- Fixing symptoms without reproducing them.

## Key takeaways

- Treat all incoming data as untrusted.
- Apply authorization and resource limits.
- Reproduce, observe, fix, and verify.

| Previous: [Chapter 071 - Build a GraphQL API](./071-build-a-graphql-api.md) | [Course home](../README.md) | Next: [Chapter 073 - Use WebSockets Directly](./073-use-websockets-directly.md) |


## References

- [Socket.IO documentation](https://socket.io/docs/v4/)

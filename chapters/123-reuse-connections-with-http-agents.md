# Chapter 123 - Reuse Connections with HTTP Agents

| Previous: [Chapter 122 - Handle HTTP Servers](./122-handle-http-servers.md) | [Course home](../README.md) | Next: [Chapter 124 - Send HTTP Client Requests](./124-send-http-client-requests.md) |

**Section:** API reference  
**Prerequisites:** HTTP methods, headers, streams, and event handling  
**Core idea:** An HTTP Agent manages connection reuse and socket scheduling for outgoing requests.

## API purpose

Connection reuse reduces setup overhead, but pools need bounds and sensible timeouts. Do not create a new agent for every request if reuse is intended. Close idle sockets when the application shuts down and configure proxy behavior intentionally.

## Example

~~~js
const https = require("node:https");

const agent = new https.Agent({
  keepAlive: true,
  maxSockets: 20,
  maxFreeSockets: 5
});

const request = https.get(
  "https://service.example.test/health",
  { agent },
  response => response.resume()
);

request.on("error", console.error);
~~~

HTTP objects have a lifecycle. Attach the needed listeners before ending the operation, bound body and connection sizes, and ensure errors produce a safe response or controlled cancellation.

## A second practical pattern

Encapsulate repeated request or response behavior in a tested helper. Make status handling, timeouts, body limits, and connection reuse explicit so callers do not have to guess.

## Solved questions

1. **What does this object represent?** An HTTP Agent manages connection reuse and socket scheduling for outgoing requests.
2. **What should happen if the request or response exceeds configured limits?** Stop processing and return or record a controlled failure.
3. **How do you avoid leaking resources?** Consume or cancel streams, end requests, and close agents during shutdown.

## Exercises with solved answers

### Exercise 1

Why set maxSockets?

**Solution:** It bounds concurrent sockets so a burst cannot create an unbounded number of connections.

### Exercise 2

Name one event or state to handle.

**Solution:** Error, timeout, end, aborted, or finished, depending on the object.

## Coding challenge: Use the HTTP API safely

Configure a reusable HTTPS agent and plan its shutdown.

**Solved solution:** Create one agent with keepAlive and socket limits, pass it to outgoing calls, use request timeouts, and destroy the agent when the service shuts down.

## Common mistakes

- Forgetting to end a ClientRequest.
- Ignoring response streams and errors.
- Changing headers after sending a response.
- Reading unbounded request bodies.

## Key takeaways

- Understand each HTTP object's responsibilities and lifecycle.
- Bound work and set timeouts.
- Consume or close streams deliberately.

| Previous: [Chapter 122 - Handle HTTP Servers](./122-handle-http-servers.md) | [Course home](../README.md) | Next: [Chapter 124 - Send HTTP Client Requests](./124-send-http-client-requests.md) |


## References

- [HTTP Agent](https://nodejs.org/api/http.html#class-httpagent)

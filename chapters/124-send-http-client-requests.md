# Chapter 124 - Send HTTP Client Requests

| Previous: [Chapter 123 - Reuse Connections with HTTP Agents](./123-reuse-connections-with-http-agents.md) | [Course home](../README.md) | Next: [Chapter 125 - Build HTTP Responses](./125-build-http-responses.md) |

**Section:** API reference  
**Prerequisites:** HTTP methods, headers, streams, and event handling  
**Core idea:** ClientRequest represents an outgoing HTTP request and provides methods to write a body, end, abort, and observe errors.

## API purpose

Always end a request, consume or discard the response body, set timeouts, and handle request errors. Validate the destination and do not forward credentials to arbitrary hosts. A timeout should cancel the request rather than merely log.

## Example

~~~js
const https = require("node:https");

const request = https.request({
  hostname: "service.example.test",
  path: "/items",
  method: "POST",
  headers: { "content-type": "application/json" },
  timeout: 5000
}, response => {
  response.resume();
  console.log(response.statusCode);
});

request.on("timeout", () => request.destroy(new Error("Request timed out")));
request.on("error", console.error);
request.end(JSON.stringify({ name: "sample" }));
~~~

HTTP objects have a lifecycle. Attach the needed listeners before ending the operation, bound body and connection sizes, and ensure errors produce a safe response or controlled cancellation.

## A second practical pattern

Encapsulate repeated request or response behavior in a tested helper. Make status handling, timeouts, body limits, and connection reuse explicit so callers do not have to guess.

## Solved questions

1. **What does this object represent?** ClientRequest represents an outgoing HTTP request and provides methods to write a body, end, abort, and observe errors.
2. **What should happen if the request or response exceeds configured limits?** Stop processing and return or record a controlled failure.
3. **How do you avoid leaking resources?** Consume or cancel streams, end requests, and close agents during shutdown.

## Exercises with solved answers

### Exercise 1

Why call response.resume when the body is not needed?

**Solution:** It consumes the response stream so the connection can be reused appropriately.

### Exercise 2

Name one event or state to handle.

**Solution:** Error, timeout, end, aborted, or finished, depending on the object.

## Coding challenge: Use the HTTP API safely

Write a JSON POST helper that times out and rejects non-success status.

**Solved solution:** Create the request with a timeout, serialize the body, collect bounded response data, resolve only for expected status codes, reject otherwise, and destroy on timeout or error.

## Common mistakes

- Forgetting to end a ClientRequest.
- Ignoring response streams and errors.
- Changing headers after sending a response.
- Reading unbounded request bodies.

## Key takeaways

- Understand each HTTP object's responsibilities and lifecycle.
- Bound work and set timeouts.
- Consume or close streams deliberately.

| Previous: [Chapter 123 - Reuse Connections with HTTP Agents](./123-reuse-connections-with-http-agents.md) | [Course home](../README.md) | Next: [Chapter 125 - Build HTTP Responses](./125-build-http-responses.md) |


## References

- [HTTP API](https://nodejs.org/api/http.html)

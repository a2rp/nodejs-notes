# Chapter 125 - Build HTTP Responses

| Previous: [Chapter 124 - Send HTTP Client Requests](./124-send-http-client-requests.md) | [Course home](../README.md) | Next: [Chapter 126 - Read HTTP Messages](./126-read-http-messages.md) |

**Section:** API reference  
**Prerequisites:** HTTP methods, headers, streams, and event handling  
**Core idea:** ServerResponse represents the response sent to an HTTP client, including status, headers, and body.

## API purpose

Set status and headers before sending the body. Do not send after the response has ended. Avoid reflecting untrusted input into headers or HTML. Include content types and cache behavior intentionally.

## Example

~~~js
const http = require("node:http");

http.createServer((req, res) => {
  res.statusCode = 201;
  res.setHeader("content-type", "application/json; charset=utf-8");
  res.end(JSON.stringify({ created: true }));
}).listen(3000);
~~~

HTTP objects have a lifecycle. Attach the needed listeners before ending the operation, bound body and connection sizes, and ensure errors produce a safe response or controlled cancellation.

## A second practical pattern

Encapsulate repeated request or response behavior in a tested helper. Make status handling, timeouts, body limits, and connection reuse explicit so callers do not have to guess.

## Solved questions

1. **What does this object represent?** ServerResponse represents the response sent to an HTTP client, including status, headers, and body.
2. **What should happen if the request or response exceeds configured limits?** Stop processing and return or record a controlled failure.
3. **How do you avoid leaking resources?** Consume or cancel streams, end requests, and close agents during shutdown.

## Exercises with solved answers

### Exercise 1

Can headers be changed after response.end?

**Solution:** No. Once the response is ended and sent, headers cannot be modified.

### Exercise 2

Name one event or state to handle.

**Solution:** Error, timeout, end, aborted, or finished, depending on the object.

## Coding challenge: Use the HTTP API safely

Build a response helper for JSON success and error payloads.

**Solved solution:** Set content-type, status, serialize the body, and ensure it is called once. Add tests for both success and client-error status, including serialization failure handling.

## Common mistakes

- Forgetting to end a ClientRequest.
- Ignoring response streams and errors.
- Changing headers after sending a response.
- Reading unbounded request bodies.

## Key takeaways

- Understand each HTTP object's responsibilities and lifecycle.
- Bound work and set timeouts.
- Consume or close streams deliberately.

| Previous: [Chapter 124 - Send HTTP Client Requests](./124-send-http-client-requests.md) | [Course home](../README.md) | Next: [Chapter 126 - Read HTTP Messages](./126-read-http-messages.md) |


## References

- [HTTP ServerResponse](https://nodejs.org/api/http.html#class-httpserverresponse)

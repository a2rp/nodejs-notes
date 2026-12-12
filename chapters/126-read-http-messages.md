# Chapter 126 - Read HTTP Messages

| Previous: [Chapter 125 - Build HTTP Responses](./125-build-http-responses.md) | [Course home](../README.md) | Next: [Chapter 127 - Create Command Line Interfaces](./127-build-command-line-interfaces.md) |

**Section:** API reference  
**Prerequisites:** HTTP methods, headers, streams, and event handling  
**Core idea:** IncomingMessage represents an incoming HTTP request or response stream and carries headers and status metadata.

## API purpose

IncomingMessage is a readable stream. Request bodies may arrive in multiple chunks, may be absent, or may exceed limits. Parse with a well-tested body parser or accumulate with strict limits. Validate method, path, headers, and content type.

## Example

~~~js
const http = require("node:http");

http.createServer((req, res) => {
  console.log(req.method, req.url);
  console.log(req.headers["content-type"]);
  let size = 0;
  req.on("data", chunk => {
    size += chunk.length;
    if (size > 1_000_000) req.destroy();
  });
  req.on("end", () => res.end("Received"));
}).listen(3000);
~~~

HTTP objects have a lifecycle. Attach the needed listeners before ending the operation, bound body and connection sizes, and ensure errors produce a safe response or controlled cancellation.

## A second practical pattern

Encapsulate repeated request or response behavior in a tested helper. Make status handling, timeouts, body limits, and connection reuse explicit so callers do not have to guess.

## Solved questions

1. **What does this object represent?** IncomingMessage represents an incoming HTTP request or response stream and carries headers and status metadata.
2. **What should happen if the request or response exceeds configured limits?** Stop processing and return or record a controlled failure.
3. **How do you avoid leaking resources?** Consume or cancel streams, end requests, and close agents during shutdown.

## Exercises with solved answers

### Exercise 1

Why limit incoming body size?

**Solution:** To reduce memory exhaustion and denial-of-service risk.

### Exercise 2

Name one event or state to handle.

**Solution:** Error, timeout, end, aborted, or finished, depending on the object.

## Coding challenge: Use the HTTP API safely

Create a JSON request parser with a 100 KB cap.

**Solved solution:** Collect chunks while counting bytes, stop and reject once the cap is exceeded, parse only after end, validate content type, and handle malformed JSON and aborted requests.

## Common mistakes

- Forgetting to end a ClientRequest.
- Ignoring response streams and errors.
- Changing headers after sending a response.
- Reading unbounded request bodies.

## Key takeaways

- Understand each HTTP object's responsibilities and lifecycle.
- Bound work and set timeouts.
- Consume or close streams deliberately.

| Previous: [Chapter 125 - Build HTTP Responses](./125-build-http-responses.md) | [Course home](../README.md) | Next: [Chapter 127 - Create Command Line Interfaces](./127-build-command-line-interfaces.md) |


## References

- [HTTP API](https://nodejs.org/api/http.html)

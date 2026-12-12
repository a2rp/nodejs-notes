# Chapter 021 - Build an HTTP Server

| Previous: [Chapter 020 - Publish a Reusable Package](./020-publish-a-reusable-package.md) | [Course home](../README.md) | Next: [Chapter 022 - Secure Traffic with HTTPS](./022-secure-traffic-with-https.md) |

**Section:** Web servers  
**Prerequisites:** Node.js basics and JavaScript functions  
**Core idea:** An HTTP server receives requests and sends responses with a status, headers, and body.

## How it works

The request object describes the incoming method, path, headers, and body stream. The response object lets the handler select a status, send headers, and finish the response. Every request should eventually receive a response.

## Example: a minimal working pattern

~~~js
const http = require("node:http");

const server = http.createServer((request, response) => {
  response.writeHead(200, { "content-type": "text/plain; charset=utf-8" });
  response.end("Hello from Node");
});

server.listen(3000, "127.0.0.1", () => {
  console.log("Listening on port 3000");
});
~~~

This example shows the smallest useful shape. Add validation, explicit error handling, and predictable cleanup before using the same idea in a larger application.

## A second practical example

Use the same API around a realistic task: isolate the operation in a named function, keep configuration separate from user data, and return a clear result to the caller. Avoid synchronous operations in request paths when they can stall unrelated work.

## Solved questions

1. **What does this API help a Node program do?** An HTTP server receives requests and sends responses with a status, headers, and body.
2. **What should you consider before using it with user-controlled input?** Validate input and restrict it to the intended resource or operation.
3. **How should failure be handled?** Check expected cases explicitly and report unexpected errors with useful private diagnostic detail.

## Exercises with solved answers

### Exercise 1

Change the server to return a JSON object with a 200 status.

**Solution:** Set content-type to application/json; charset=utf-8 and end with JSON.stringify({ ok: true }).

### Exercise 2

Name one failure case worth testing.

**Solution:** Test missing, malformed, or unauthorized input as appropriate, and confirm the program returns a predictable result without leaking sensitive details.

## Coding challenge: Apply the API safely

Add a route for /health that returns JSON and a 404 for other paths.

**Solved solution:** Compare request.url with /health, send JSON for that route, and otherwise use a 404 status and not-found message. Ensure each branch calls response.end.

## Common mistakes

- Using a synchronous API in a latency-sensitive request handler.
- Trusting input without validation.
- Ignoring error paths or leaving resources open.

## Key takeaways

- Understand what the API returns and how it reports failures.
- Validate input at boundaries and use safe defaults.
- Test normal, missing, and invalid cases.

| Previous: [Chapter 020 - Publish a Reusable Package](./020-publish-a-reusable-package.md) | [Course home](../README.md) | Next: [Chapter 022 - Secure Traffic with HTTPS](./022-secure-traffic-with-https.md) |


## References

- [HTTP server API](https://nodejs.org/api/http.html)

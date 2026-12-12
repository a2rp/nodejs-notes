# Chapter 022 - Secure Traffic with HTTPS

| Previous: [Chapter 021 - Build an HTTP Server](./021-build-an-http-server.md) | [Course home](../README.md) | Next: [Chapter 023 - Work with Files](./023-work-with-files.md) |

**Section:** Web servers  
**Prerequisites:** Node.js basics and JavaScript functions  
**Core idea:** HTTPS protects HTTP traffic with TLS encryption and server identity verification.

## How it works

A TLS server needs a private key and certificate. Never commit a private key. Local development certificates are not suitable public identity credentials. In deployment, use a trusted certificate process or a maintained reverse proxy, while protecting traffic between services as required.

## Example: a minimal working pattern

~~~js
const https = require("node:https");
const fs = require("node:fs");

const options = {
  key: fs.readFileSync("./local-key.pem"),
  cert: fs.readFileSync("./local-cert.pem")
};

https.createServer(options, (request, response) => {
  response.writeHead(200, { "content-type": "text/plain" });
  response.end("Encrypted connection");
}).listen(3443);
~~~

This example shows the smallest useful shape. Add validation, explicit error handling, and predictable cleanup before using the same idea in a larger application.

## A second practical example

Use the same API around a realistic task: isolate the operation in a named function, keep configuration separate from user data, and return a clear result to the caller. Avoid synchronous operations in request paths when they can stall unrelated work.

## Solved questions

1. **What does this API help a Node program do?** HTTPS protects HTTP traffic with TLS encryption and server identity verification.
2. **What should you consider before using it with user-controlled input?** Validate input and restrict it to the intended resource or operation.
3. **How should failure be handled?** Check expected cases explicitly and report unexpected errors with useful private diagnostic detail.

## Exercises with solved answers

### Exercise 1

Why should a private key be excluded from version control?

**Solution:** Anyone with the key could impersonate the server. Store secrets in controlled deployment configuration and rotate exposed keys.

### Exercise 2

Name one failure case worth testing.

**Solution:** Test missing, malformed, or unauthorized input as appropriate, and confirm the program returns a predictable result without leaking sensitive details.

## Coding challenge: Apply the API safely

Write a deployment checklist for an HTTPS endpoint.

**Solved solution:** Require a valid certificate, protected key, renewal monitoring, modern TLS configuration, secure cookies, and a tested production route.

## Common mistakes

- Using a synchronous API in a latency-sensitive request handler.
- Trusting input without validation.
- Ignoring error paths or leaving resources open.

## Key takeaways

- Understand what the API returns and how it reports failures.
- Validate input at boundaries and use safe defaults.
- Test normal, missing, and invalid cases.

| Previous: [Chapter 021 - Build an HTTP Server](./021-build-an-http-server.md) | [Course home](../README.md) | Next: [Chapter 023 - Work with Files](./023-work-with-files.md) |


## References

- [HTTPS API](https://nodejs.org/api/https.html)

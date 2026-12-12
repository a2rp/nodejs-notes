# Chapter 092 - Build with HTTP2

| Previous: [Chapter 091 - Use WebAssembly from Node.js](./091-use-webassembly-from-nodejs.md) | [Course home](../README.md) | Next: [Chapter 093 - Measure Runtime Performance](./093-measure-runtime-performance.md) |

**Section:** Advanced runtime  
**Prerequisites:** Node.js fundamentals and production basics  
**Core idea:** HTTP/2 multiplexes multiple streams over a single connection and commonly uses TLS in browser-facing deployments.

## How it works

HTTP/2 uses streams and pseudo-headers rather than the HTTP/1 request-response shape. Use a maintained TLS setup, understand reverse-proxy negotiation, and test clients and intermediaries. Do not assume an application benefits without measuring its traffic patterns.

## Example

~~~js
const http2 = require("node:http2");
const fs = require("node:fs");

const server = http2.createSecureServer({
  key: fs.readFileSync("./local-key.pem"),
  cert: fs.readFileSync("./local-cert.pem")
});

server.on("stream", (stream, headers) => {
  stream.respond({ ":status": 200, "content-type": "text/plain" });
  stream.end("Hello over HTTP/2");
});
~~~

This API is specialized. Use it only when the application requirement justifies the added complexity. Keep credentials and untrusted input away from evaluation boundaries, and test resource and failure behavior.

## A second practical pattern

Measure before optimizing, test through the same proxy and client path used in deployment, and document any protocol or isolation assumptions. Prefer a simpler built-in approach if it meets the requirement.

## Solved questions

1. **What does this advanced feature offer?** HTTP/2 multiplexes multiple streams over a single connection and commonly uses TLS in browser-facing deployments.
2. **What limitation is easy to overlook?** A specialized runtime feature does not automatically improve speed or guarantee security.
3. **What should be done before production use?** Validate the threat model, measure the workload, and test deployment-path behavior.

## Exercises with solved answers

### Exercise 1

What benefit does multiplexing provide?

**Solution:** Multiple request streams can share one connection without waiting for each response to finish serially.

### Exercise 2

Name a relevant test or measurement.

**Solution:** Test protocol negotiation, boundary conversion, timeout behavior, or resource consumption according to the feature.

## Coding challenge: Evaluate the feature

Plan how an application behind a proxy can support HTTP/2 safely.

**Solved solution:** Terminate or pass TLS according to infrastructure design, verify protocol negotiation, configure headers and timeouts, test streaming behavior, and measure performance under expected clients.

## Common mistakes

- Treating an advanced API as a security boundary without evidence.
- Assuming a performance benefit without measurement.
- Ignoring protocol and deployment infrastructure behavior.

## Key takeaways

- Understand the feature's scope and limitations.
- Apply isolation and resource controls for untrusted work.
- Measure realistic behavior before adopting complexity.

| Previous: [Chapter 091 - Use WebAssembly from Node.js](./091-use-webassembly-from-nodejs.md) | [Course home](../README.md) | Next: [Chapter 093 - Measure Runtime Performance](./093-measure-runtime-performance.md) |


## References

- [HTTP/2 API](https://nodejs.org/api/http2.html)

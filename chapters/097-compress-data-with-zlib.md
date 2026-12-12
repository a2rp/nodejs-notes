# Chapter 097 - Compress Data with Zlib

| Previous: [Chapter 096 - Build TCP Connections](./096-build-tcp-connections.md) | [Course home](../README.md) | Next: [Chapter 098 - Build a Complete Node.js Service](./098-build-a-complete-nodejs-service.md) |

**Section:** Networking  
**Prerequisites:** Streams, HTTP, and asynchronous error handling  
**Core idea:** Zlib provides compression and decompression streams for reducing data size or reading compressed files.

## How it works

Streaming compression avoids loading large inputs fully into memory. Compression consumes CPU and may not help already-compressed or tiny data. When decompressing untrusted content, limit expanded size and processing time to reduce decompression-bomb risk.

## Example

~~~js
const fs = require("node:fs");
const zlib = require("node:zlib");
const { pipeline } = require("node:stream/promises");

async function gzipFile(input, output) {
  await pipeline(
    fs.createReadStream(input),
    zlib.createGzip(),
    fs.createWriteStream(output)
  );
}

gzipFile("events.log", "events.log.gz").catch(console.error);
~~~

Before using this pattern in a service, define input limits, cleanup behavior, timeouts, and a safe failure response. Test it with the same class of data and deployment path expected in practice.

## A second practical pattern

Wrap the operation in a function that accepts explicit inputs. Keep secrets and protocol details in protected configuration. Add a test for normal input and for a connection or stream failure.

## Solved questions

1. **What does this topic provide?** Zlib provides compression and decompression streams for reducing data size or reading compressed files.
2. **What must be explicit for reliable behavior?** Framing or validation, timeouts, resource limits, and cleanup.
3. **How should the example be tested?** Exercise the normal path, invalid data, and a failed or closed resource.

## Exercises with solved answers

### Exercise 1

Why use pipeline for compression?

**Solution:** It connects streams, propagates errors, and handles cleanup when a stage fails.

### Exercise 2

Name a limitation or risk.

**Solution:** CPU cost, untrusted data expansion, partial network messages, or missing cleanup, depending on the topic.

## Coding challenge: Add a robust feature

Compress a file and verify the output can be decompressed.

**Solved solution:** Use a read stream piped through createGzip into a write stream with pipeline; then reverse the stages with createGunzip into a separate output and compare content.

## Common mistakes

- Disabling TLS verification to bypass a certificate error.
- Treating TCP chunk boundaries as message boundaries.
- Decompressing unbounded untrusted data.
- Mixing HTTP, business, and persistence logic in one handler.

## Key takeaways

- Keep low-level protocols bounded and explicitly framed.
- Use streams and pipeline for large data.
- Build complete services from testable layers with safe operations.

| Previous: [Chapter 096 - Build TCP Connections](./096-build-tcp-connections.md) | [Course home](../README.md) | Next: [Chapter 098 - Build a Complete Node.js Service](./098-build-a-complete-nodejs-service.md) |


## References

- [Zlib API](https://nodejs.org/api/zlib.html)

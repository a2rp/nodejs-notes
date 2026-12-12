# Chapter 029 - Work with Buffers

| Previous: [Chapter 028 - Process Data with Streams](./028-process-data-with-streams.md) | [Course home](../README.md) | Next: [Chapter 030 - Protect Data with Crypto](./030-protect-data-with-crypto.md) |

**Section:** Core modules  
**Prerequisites:** JavaScript functions, promises, and error handling  
**Core idea:** A Buffer stores raw bytes, which are used for files, network packets, and binary encodings.

## How it works

Strings are characters; buffers are bytes. Encodings such as utf8 turn text into bytes. Buffer.alloc initializes memory safely; avoid unsafe allocation unless every byte is overwritten before it can be read. Validate byte lengths when parsing external binary data.

## Example: a focused operation

~~~js
const bytes = Buffer.from("Hello", "utf8");
console.log(bytes);
console.log(bytes.toString("utf8"));
console.log(bytes.length);

const header = Buffer.alloc(4);
header.writeUInt32BE(513, 0);
console.log(header.readUInt32BE(0));
~~~

Keep sensitive values out of logs. Wrap reusable behavior in functions, use promise or callback APIs consistently, and handle expected errors at the boundary.

## A second practical pattern

For user-supplied values, validate type, size, and allowed range before calling a low-level API. Return a predictable result and ensure cleanup or cancellation when the operation is no longer needed.

## Solved questions

1. **What does this module or API help you do?** A Buffer stores raw bytes, which are used for files, network packets, and binary encodings.
2. **What should you do before passing untrusted data to it?** Validate the input and enforce size and range limits.
3. **Why must errors be handled?** The operation may fail because of invalid input, unavailable resources, or external conditions.

## Exercises with solved answers

### Exercise 1

Create a buffer from the word Node and convert it back to text.

**Solution:** Use Buffer.from("Node", "utf8") then call toString("utf8").

### Exercise 2

Name one edge case to include in a test.

**Solution:** Test an empty value, an invalid range, a missing resource, or a rejected operation, as appropriate.

## Coding challenge: Build a safe helper

Encode a 16-bit unsigned number into two bytes and decode it.

**Solved solution:** Allocate two initialized bytes, use writeUInt16BE(value, 0), then readUInt16BE(0). Validate the number is between 0 and 65535.

## Common mistakes

- Assuming callbacks run exactly on schedule.
- Trusting bytes, names, or values received from outside the program.
- Ignoring errors, limits, or cancellation.

## Key takeaways

- Understand the data model and failure behavior of each API.
- Validate inputs and use safe defaults.
- Test successful, invalid, and unavailable cases.

| Previous: [Chapter 028 - Process Data with Streams](./028-process-data-with-streams.md) | [Course home](../README.md) | Next: [Chapter 030 - Protect Data with Crypto](./030-protect-data-with-crypto.md) |


## References

- [Buffer API](https://nodejs.org/api/buffer.html)

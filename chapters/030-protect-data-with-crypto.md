# Chapter 030 - Protect Data with Crypto

| Previous: [Chapter 029 - Work with Buffers](./029-work-with-buffers.md) | [Course home](../README.md) | Next: [Chapter 031 - Schedule Work with Timers](./031-schedule-work-with-timers.md) |

**Section:** Core modules  
**Prerequisites:** JavaScript functions, promises, and error handling  
**Core idea:** Cryptographic APIs support hashes, random values, signatures, and encryption; each has a distinct purpose.

## How it works

Use cryptographically secure random bytes for tokens and secrets. A hash is one-way and useful for integrity checks, but a fast hash is not suitable for password storage. Passwords need a purpose-built slow password hashing scheme with a unique salt. Never invent an encryption format or hard-code keys.

## Example: a focused operation

~~~js
const { randomBytes, createHash } = require("node:crypto");

const token = randomBytes(24).toString("hex");
const digest = createHash("sha256")
  .update("sample message")
  .digest("hex");

console.log(token.length, digest.length);
~~~

Keep sensitive values out of logs. Wrap reusable behavior in functions, use promise or callback APIs consistently, and handle expected errors at the boundary.

## A second practical pattern

For user-supplied values, validate type, size, and allowed range before calling a low-level API. Return a predictable result and ensure cleanup or cancellation when the operation is no longer needed.

## Solved questions

1. **What does this module or API help you do?** Cryptographic APIs support hashes, random values, signatures, and encryption; each has a distinct purpose.
2. **What should you do before passing untrusted data to it?** Validate the input and enforce size and range limits.
3. **Why must errors be handled?** The operation may fail because of invalid input, unavailable resources, or external conditions.

## Exercises with solved answers

### Exercise 1

Should SHA-256 alone be used to store user passwords?

**Solution:** No. Use a password-specific hashing function designed to resist guessing, with appropriate parameters and salts.

### Exercise 2

Name one edge case to include in a test.

**Solution:** Test an empty value, an invalid range, a missing resource, or a rejected operation, as appropriate.

## Coding challenge: Build a safe helper

Generate a URL-safe random token and store only a hash of it.

**Solved solution:** Generate sufficient random bytes, encode the token for transport, hash the token with a cryptographic hash, store the digest, and compare digests safely when validating. Protect the original token in transit.

## Common mistakes

- Assuming callbacks run exactly on schedule.
- Trusting bytes, names, or values received from outside the program.
- Ignoring errors, limits, or cancellation.

## Key takeaways

- Understand the data model and failure behavior of each API.
- Validate inputs and use safe defaults.
- Test successful, invalid, and unavailable cases.

| Previous: [Chapter 029 - Work with Buffers](./029-work-with-buffers.md) | [Course home](../README.md) | Next: [Chapter 031 - Schedule Work with Timers](./031-schedule-work-with-timers.md) |


## References

- [Crypto API](https://nodejs.org/api/crypto.html)

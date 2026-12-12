# Chapter 031 - Schedule Work with Timers

| Previous: [Chapter 030 - Protect Data with Crypto](./030-protect-data-with-crypto.md) | [Course home](../README.md) | Next: [Chapter 032 - Resolve Network Names with DNS](./032-resolve-network-names-with-dns.md) |

**Section:** Core modules  
**Prerequisites:** JavaScript functions, promises, and error handling  
**Core idea:** Timers schedule callbacks or repeated work; they do not guarantee exact execution times.

## How it works

Use setTimeout for a one-time delayed action and setInterval for repeated scheduling. Clear timers when work is no longer needed. A busy event loop delays callbacks, so the requested delay is a minimum wait, not a precise deadline.

## Example: a focused operation

~~~js
const timeout = setTimeout(() => {
  console.log("One delayed action");
}, 500);

const interval = setInterval(() => {
  console.log("Repeat while needed");
}, 1000);

setTimeout(() => clearInterval(interval), 3200);
~~~

Keep sensitive values out of logs. Wrap reusable behavior in functions, use promise or callback APIs consistently, and handle expected errors at the boundary.

## A second practical pattern

For user-supplied values, validate type, size, and allowed range before calling a low-level API. Return a predictable result and ensure cleanup or cancellation when the operation is no longer needed.

## Solved questions

1. **What does this module or API help you do?** Timers schedule callbacks or repeated work; they do not guarantee exact execution times.
2. **What should you do before passing untrusted data to it?** Validate the input and enforce size and range limits.
3. **Why must errors be handled?** The operation may fail because of invalid input, unavailable resources, or external conditions.

## Exercises with solved answers

### Exercise 1

How do you stop a repeating timer?

**Solution:** Keep the handle returned by setInterval and pass it to clearInterval.

### Exercise 2

Name one edge case to include in a test.

**Solution:** Test an empty value, an invalid range, a missing resource, or a rejected operation, as appropriate.

## Coding challenge: Build a safe helper

Implement a cancellable pause that resolves after a duration or can be cancelled.

**Solved solution:** Return an object containing a promise and a cancel function. Store the timeout handle, clear it on cancel, and settle the promise at most once.

## Common mistakes

- Assuming callbacks run exactly on schedule.
- Trusting bytes, names, or values received from outside the program.
- Ignoring errors, limits, or cancellation.

## Key takeaways

- Understand the data model and failure behavior of each API.
- Validate inputs and use safe defaults.
- Test successful, invalid, and unavailable cases.

| Previous: [Chapter 030 - Protect Data with Crypto](./030-protect-data-with-crypto.md) | [Course home](../README.md) | Next: [Chapter 032 - Resolve Network Names with DNS](./032-resolve-network-names-with-dns.md) |


## References

- [Timers API](https://nodejs.org/api/timers.html)

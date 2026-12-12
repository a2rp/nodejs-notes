# Chapter 032 - Resolve Network Names with DNS

| Previous: [Chapter 031 - Schedule Work with Timers](./031-schedule-work-with-timers.md) | [Course home](../README.md) | Next: [Chapter 033 - Check Program Assumptions](./033-check-program-assumptions.md) |

**Section:** Core modules  
**Prerequisites:** JavaScript functions, promises, and error handling  
**Core idea:** DNS converts hostnames into network records such as IP addresses and mail-routing data.

## How it works

DNS lookups can fail, return multiple records, and change over time. Avoid assuming one address or hard-coding a result indefinitely. For network clients, validate hostnames and consider timeouts and address-family behavior.

## Example: a focused operation

~~~js
const dns = require("node:dns/promises");

async function lookupHost(host) {
  const result = await dns.lookup(host);
  return { address: result.address, family: result.family };
}

lookupHost("localhost")
  .then(console.log)
  .catch(error => console.error("Lookup failed:", error.message));
~~~

Keep sensitive values out of logs. Wrap reusable behavior in functions, use promise or callback APIs consistently, and handle expected errors at the boundary.

## A second practical pattern

For user-supplied values, validate type, size, and allowed range before calling a low-level API. Return a predictable result and ensure cleanup or cancellation when the operation is no longer needed.

## Solved questions

1. **What does this module or API help you do?** DNS converts hostnames into network records such as IP addresses and mail-routing data.
2. **What should you do before passing untrusted data to it?** Validate the input and enforce size and range limits.
3. **Why must errors be handled?** The operation may fail because of invalid input, unavailable resources, or external conditions.

## Exercises with solved answers

### Exercise 1

Handle a rejected hostname lookup without crashing the process.

**Solution:** Await the lookup in try/catch or attach catch to the returned promise, then report a concise failure.

### Exercise 2

Name one edge case to include in a test.

**Solution:** Test an empty value, an invalid range, a missing resource, or a rejected operation, as appropriate.

## Coding challenge: Build a safe helper

Write an async function that returns all IPv4 records for a host.

**Solved solution:** Call dns.resolve4(host), return the array, and handle lookup errors in the caller. Set a timeout policy for the broader network operation separately.

## Common mistakes

- Assuming callbacks run exactly on schedule.
- Trusting bytes, names, or values received from outside the program.
- Ignoring errors, limits, or cancellation.

## Key takeaways

- Understand the data model and failure behavior of each API.
- Validate inputs and use safe defaults.
- Test successful, invalid, and unavailable cases.

| Previous: [Chapter 031 - Schedule Work with Timers](./031-schedule-work-with-timers.md) | [Course home](../README.md) | Next: [Chapter 033 - Check Program Assumptions](./033-check-program-assumptions.md) |


## References

- [DNS API](https://nodejs.org/api/dns.html)

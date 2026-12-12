# Chapter 026 - Parse and Build URLs

| Previous: [Chapter 025 - Inspect the Operating System](./025-inspect-the-operating-system.md) | [Course home](../README.md) | Next: [Chapter 027 - Work with Events](./027-work-with-events.md) |

**Section:** Core modules  
**Prerequisites:** JavaScript functions, objects, and basic error handling  
**Core idea:** The URL API parses structured addresses and safely builds query parameters.

## How it works

A URL has separate protocol, host, path, and query components. Use URLSearchParams rather than hand-building query strings. When accepting a destination from a user, allowlist schemes and hosts to prevent unsafe redirects or server-side request forgery.

## Example: use the built-in API

~~~js
const address = new URL("https://example.test/search?q=node&page=2");
console.log(address.pathname);
console.log(address.searchParams.get("q"));

const next = new URL("/users", "https://api.example.test");
next.searchParams.set("active", "true");
console.log(next.toString());
~~~

Keep the operation in a function so it can be reused and tested. Check the official behavior of each option in the runtime documentation available with your installed version; do not guess at edge cases.

## Another practical pattern

A useful second step is to validate input, perform one focused operation, and return a plain value. Let the caller decide whether to print, store, or send that result. This makes code easier to reuse and test.

## Solved questions

1. **What does this module help a program do?** The URL API parses structured addresses and safely builds query parameters.
2. **What is a good reason to wrap the operation in a function?** It makes behavior reusable, easier to test, and easier to give clear inputs and outputs.
3. **What should happen when the operation fails?** The error should reach a caller that can respond appropriately; do not hide it.

## Exercises with solved answers

### Exercise 1

Read a limit query parameter and default it to 10.

**Solution:** Use Number(url.searchParams.get("limit") ?? 10), then validate that it is a positive bounded integer.

### Exercise 2

Name one edge case to test.

**Solution:** Test empty or malformed input, an unavailable resource, or a listener/consumer failure, depending on the operation.

## Coding challenge: Build a small utility

Build a URL for a filtered list with status and page query values.

**Solved solution:** Create a URL with a trusted base, set status and page using searchParams.set, then serialize it with toString. Validate the values before using them.

## Common mistakes

- Assuming a machine, input, or event is always available.
- Ignoring failure and cleanup paths.
- Building unbounded work that can consume too much memory.

## Key takeaways

- Use built-in modules for focused, well-defined tasks.
- Validate inputs and handle failures explicitly.
- Prefer reusable functions and test normal and edge cases.

| Previous: [Chapter 025 - Inspect the Operating System](./025-inspect-the-operating-system.md) | [Course home](../README.md) | Next: [Chapter 027 - Work with Events](./027-work-with-events.md) |


## References

- [URL API](https://nodejs.org/api/url.html)

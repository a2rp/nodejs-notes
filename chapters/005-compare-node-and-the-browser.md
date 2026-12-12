# Chapter 005 - Compare Node.js and the Browser

| Previous: [Chapter 004](./004-understand-javascript-requirements.md) | [Course home](../README.md) | Next: [Chapter 006 - Use the Command Line](./006-use-the-command-line.md) |

**Section:** Foundations  
**Prerequisites:** Chapters 002-004  
**Core idea:** JavaScript syntax is shared between environments, but APIs differ. Browsers expose page and DOM features; Node exposes process, filesystem, and server APIs.

## Browser APIs and Node APIs

~~~js
// Node:
console.log(process.cwd());
~~~

~~~js
// Browser:
document.querySelector("#status").textContent = "Ready";
~~~

A normal Node process does not have a page to query, so document is undefined unless a separate DOM implementation is installed.

## Share language logic

~~~js
function formatName(first, last) {
  return [first, last].filter(Boolean).join(" ");
}

console.log(formatName("Asha", "Rao"));
~~~

Pure functions that only use inputs and return values are often easy to share between browser and server code.

## Use runtime-specific APIs intentionally

Do not import filesystem code into frontend bundles or assume browser storage exists in Node. Keep environment-specific modules at the edge of an application.

## Quick questions with solved answers

1. **Where does document.querySelector normally run?** In a browser page.
2. **Where does process.cwd run?** In Node.js.
3. **Can ordinary JavaScript functions be shared?** Yes, when they do not depend on environment-specific globals.

## Exercises with solved answers

### Exercise 1: Name two Node-specific globals

**Solution:** process and Buffer.

### Exercise 2: Write a portable formatter

**Solution:**

~~~js
const formatGreeting = name => "Hello, " + name;
console.log(formatGreeting("Mira"));
~~~

## Coding challenge: Print an environment report

Create a Node script that prints the platform and runtime version without using window or document.

**Solved solution:**

~~~js
console.log({
  platform: process.platform,
  nodeVersion: process.version
});
~~~

## Common mistakes

- Assuming a browser global exists on the server.
- Importing server-only modules into browser code.
- Mixing environment-specific behavior into reusable business logic.

## Key takeaways

- JavaScript is the language; the host environment supplies APIs.
- Browser DOM APIs and Node core APIs serve different environments.
- Keep shared logic free from unnecessary environment assumptions.

| Previous: [Chapter 004](./004-understand-javascript-requirements.md) | [Course home](../README.md) | Next: [Chapter 006 - Use the Command Line](./006-use-the-command-line.md) |


## References

- [Node.js versus the browser](https://nodejs.org/en/learn/getting-started/the-difference-between-nodejs-and-the-browser)

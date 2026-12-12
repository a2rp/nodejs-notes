# Chapter 007 - Understand V8

| Previous: [Chapter 006 - ](./006-use-the-command-line.md) | [Course home](../README.md) | Next: [Chapter 008 - Understand Node.js Architecture](./008-understand-node-architecture.md) |

**Section:** Runtime foundations  
**Prerequisites:** Chapters 002-006  
**Core idea:** V8 is the JavaScript engine used by Node.js. It parses and executes JavaScript and optimizes frequently used code. Node adds APIs around the engine.

## Inspect the runtime versions

~~~js
console.log("Node:", process.version);
console.log("V8:", process.versions.v8);
~~~

The V8 version is tied to the Node release. A language feature available in a recent browser may require a newer Node runtime.

## Engine versus runtime

~~~text
Your JavaScript
      |
      v
V8 engine: parses, compiles, executes JavaScript
      |
      v
Node runtime: supplies filesystem, networking, process APIs
~~~

V8 does not itself provide the Node filesystem API. Node connects JavaScript execution with runtime libraries and operating-system facilities.

## Quick questions with solved answers

1. **What is V8?** A JavaScript engine.
2. **Does V8 provide Node's filesystem API?** No; Node supplies that runtime API.
3. **How can a script inspect its V8 version?** Read process.versions.v8.

## Exercises with solved answers

### Exercise 1: Print both versions

**Solution:**

~~~js
console.log({ node: process.version, v8: process.versions.v8 });
~~~

### Exercise 2: Check a runtime feature

**Solution:**

~~~js
console.log(typeof Promise, typeof fetch);
~~~

The result depends on the installed Node release and build.

## Coding challenge: Runtime diagnostics

Create a diagnostic object with Node version, V8 version, platform, and architecture.

**Solved solution:**

~~~js
console.log({
  node: process.version,
  v8: process.versions.v8,
  platform: process.platform,
  architecture: process.arch
});
~~~

## Common mistakes

- Treating V8 and Node.js as the same product.
- Assuming all Node releases include the same V8 capabilities.
- Benchmarking one short run and drawing conclusions about engine performance.

## Key takeaways

- V8 executes JavaScript; Node supplies server and operating-system APIs.
- Runtime version determines available features and support.
- Inspect the version on the machine that actually runs the program.

| Previous: [Chapter 006 - ](./006-use-the-command-line.md) | [Course home](../README.md) | Next: [Chapter 008 - Understand Node.js Architecture](./008-understand-node-architecture.md) |


## References

- [V8 JavaScript engine](https://v8.dev/docs)

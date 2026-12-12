# Chapter 001 - Follow the Node.js Learning Roadmap

| Course home: [README](../README.md) | Next: [Chapter 002 - Understand Node.js](./002-understand-nodejs.md) |

**Section:** Foundations  
**Prerequisites:** Basic computer use and JavaScript fundamentals  
**Core idea:** Node.js lets JavaScript run outside a web page. This course moves from runtime fundamentals to web services, databases, testing, production operations, and optional hardware projects.

## The path through the course

1. **Foundations:** runtime, installation, JavaScript requirements, command line, V8, and the event loop.
2. **Asynchronous JavaScript:** callbacks, promises, async functions, errors, and cancellation patterns.
3. **Modules and packages:** CommonJS, ES modules, npm, package metadata, scripts, dependencies, and publishing.
4. **Node built-ins:** HTTP, HTTPS, files, paths, operating-system details, URLs, events, streams, buffers, crypto, timers, DNS, assertions, and terminal input.
5. **Web applications:** Express, middleware, REST APIs, authentication concepts, and frontend integration.
6. **Data stores:** MySQL and MongoDB fundamentals and CRUD queries.
7. **Modern application work:** GraphQL, real-time messaging, debugging, automated tests, TypeScript, linting, and formatting.
8. **Production systems:** environment configuration, CI/CD, security, deployment, logs, observability, performance, and process scaling.
9. **Advanced runtime topics:** child processes, clusters, worker threads, microservices, WebAssembly, HTTP/2, TLS, networking, and compression.
10. **Reference and practice:** examples, knowledge checks, exercises, a study plan, and optional Raspberry Pi projects.

## How to study each chapter

Use a supported Node.js LTS version for practice. Run each example from a small project, change one input, and predict the output before executing it. Keep secrets out of source files and do not expose a development server directly to the public internet.

When a chapter shows a command, run it from the folder named in the instructions. When it shows a server endpoint, test both the expected response and at least one invalid request. When it shows asynchronous work, test the success and failure paths.

## Example: confirm the runtime

~~~sh
node --version
npm --version
~~~

Use the version manager or installer configured for your computer. The important learning habit is to know which runtime version a project uses and keep that choice reproducible.

## Example: run a JavaScript file

Create `hello.js`:

~~~js
const name = "Node learner";
console.log(`Hello, ${name}!`);
~~~

Run it from the same directory:

~~~sh
node hello.js
~~~

Expected output:

~~~text
Hello, Node learner!
~~~

## Example: plan a tiny server project

Start with a clear project layout rather than placing every concern in one file:

~~~text
src/
  server.js
  routes/
  services/
test/
package.json
~~~

The later chapters explain when each folder is useful; a tiny program does not need empty folders just to look organized.

## Quick questions with solved answers

1. **What does Node.js provide?** A JavaScript runtime outside a browser, with APIs for tasks such as files, processes, networking, and streams.
2. **Why learn the runtime before a web framework?** Framework behavior depends on modules, asynchronous code, HTTP, errors, and packages provided by the runtime.
3. **Should every project use every topic in this course?** No. Learn the fundamentals, then choose tools that fit the application.
4. **What should you do before deploying an example server?** Add appropriate validation, configuration, security controls, and production error handling.

## Exercises with solved answers

### Exercise 1: Name the first three learning stages

**Solution:** Foundations; asynchronous JavaScript; modules and packages.

### Exercise 2: Write a command to print the Node.js version

**Solution:**

~~~sh
node --version
~~~

### Exercise 3: Identify the correct place for a secret key

**Solution:** Store it in protected environment configuration or a secrets manager; do not commit it to JavaScript source or a public repository.

## Coding challenge: Build a runtime greeting

Create a script that prints the runtime version and a friendly greeting. Include a default name when no command-line argument is passed.

**Solved solution:**

~~~js
const name = process.argv[2] || "Node learner";
console.log(`Running on ${process.version}`);
console.log(`Welcome, ${name}!`);
~~~

Run it with:

~~~sh
node hello.js Asha
~~~

## Key takeaways

- Node.js is a runtime, not a browser and not a framework.
- Learn runtime fundamentals before building Express applications.
- Practice examples locally and keep project configuration reproducible.
- Security, testing, and operations are part of building a useful server application.

| Course home: [README](../README.md) | Next: [Chapter 002 - Understand Node.js](./002-understand-nodejs.md) |


## References

- [Node.js documentation](https://nodejs.org/docs/latest/api/)

# Chapter 129 - Create a Node.js Server

| Previous: [Chapter 128 - Choose a Node.js Coding Workspace](./128-choose-a-nodejs-coding-workspace.md) | [Course home](../README.md) | Next: [Chapter 130 - Check Your Knowledge with a Quiz](./130-check-your-knowledge-with-a-quiz.md) |

**Section:** Tools and resources  
**Prerequisites:** Node.js basics, terminal use, and JavaScript functions  
**Core idea:** A Node.js server listens on a network address and responds to incoming client requests.

## How to use it

A server has a lifecycle: create, listen, handle requests, then close. Use appropriate status codes and headers, validate requests, and avoid blocking work in handlers. Configure the host intentionally; binding to all interfaces can expose a development server to a network.

## Example

~~~js
const http = require("node:http");

const server = http.createServer((request, response) => {
  if (request.url === "/") {
    response.writeHead(200, { "content-type": "text/plain; charset=utf-8" });
    return response.end("Welcome");
  }
  response.writeHead(404, { "content-type": "text/plain; charset=utf-8" });
  response.end("Not found");
});

server.listen(3000, "127.0.0.1");
~~~

Keep the project small while learning. Run each example locally, read the full error when something fails, and verify that your current working directory and runtime configuration are correct.

## A second practical pattern

Separate one-time setup from repeated behavior. Use named functions for operations, add expected error handling, and write down how to run the example so another learner can reproduce it.

## Solved questions

1. **What is the main purpose?** A Node.js server listens on a network address and responds to incoming client requests.
2. **What should a beginner verify first?** Confirm the runtime, configuration, input, and expected result.
3. **How should mistakes be handled?** Reduce the problem to a small reproduction, inspect the error, fix the cause, and rerun the check.

## Exercises with solved answers

### Exercise 1

Why send a 404 for an unknown path?

**Solution:** It tells the client that the requested resource does not exist instead of returning a misleading success.

### Exercise 2

Name one useful check before finishing.

**Solution:** Run the example from a fresh terminal and confirm normal and failure behavior.

## Coding challenge: Apply the chapter

Add /health and a graceful shutdown signal.

**Solved solution:** Return JSON from /health, listen on a configured port, and on SIGTERM call server.close before closing dependencies. Include a bounded fallback for stuck connections.

## Common mistakes

- Running commands in the wrong folder.
- Forgetting resource cleanup or a not-found path.
- Treating quiz answers as a substitute for building and testing.
- Skipping explanation of why a result is correct.

## Key takeaways

- Keep steps reproducible.
- Run and inspect examples, not just read them.
- Explain and test every answer.

| Previous: [Chapter 128 - Choose a Node.js Coding Workspace](./128-choose-a-nodejs-coding-workspace.md) | [Course home](../README.md) | Next: [Chapter 130 - Check Your Knowledge with a Quiz](./130-check-your-knowledge-with-a-quiz.md) |


## References

- [HTTP API](https://nodejs.org/api/http.html)

# Chapter 042 - Build Your First Express App

| Previous: [Chapter 041 - Choose a Node Framework](./041-choose-a-node-framework.md) | [Course home](../README.md) | Next: [Chapter 043 - Add Express Middleware](./043-add-express-middleware.md) |

**Section:** Express  
**Prerequisites:** Node.js modules, HTTP basics, and asynchronous JavaScript  
**Core idea:** Express is a minimal web framework that adds routing and middleware to Node HTTP servers.

## How to think about it

Create an application, register a method and path handler, and start listening on a port. Add JSON body parsing before routes that consume JSON. Keep the app definition separate from the startup file so tests can import the app without binding a real port.

## Example

~~~js
import express from "express";

const app = express();
app.get("/", (request, response) => {
  response.send("Hello, Express");
});

app.listen(3000, () => {
  console.log("Server ready on port 3000");
});
~~~

Keep route behavior small and predictable. Separate startup from application construction, validate input before it reaches business logic, and return an appropriate status and response body.

## A second practical example

A useful application has a successful path, a missing-resource path, and an invalid-input path. Add these deliberately instead of relying on incidental framework behavior. Log private diagnostics, but return safe client messages.

## Solved questions

1. **What is the main benefit of this topic?** Express is a minimal web framework that adds routing and middleware to Node HTTP servers.
2. **Why does ordering matter?** Request processing follows registration and control-flow order.
3. **What should an API do with invalid data?** Reject it with a clear client error and avoid performing the operation.

## Exercises with solved answers

### Exercise 1

Add a GET /health route returning { ok: true } as JSON.

**Solution:** Use app.get("/health", (req, res) => res.json({ ok: true })).

### Exercise 2

Name one useful response case to test.

**Solution:** Test a successful request, invalid input, and a missing resource. Verify status and JSON shape.

## Coding challenge: Build a small application feature

Create an app with home and health routes and a not-found response.

**Solved solution:** Register the two GET handlers, then add a final middleware that returns status 404 and a small JSON error object. Export the app separately from listen.

## Common mistakes

- Putting middleware after the route that depends on it.
- Sending multiple responses or forgetting to finish a request.
- Trusting client-supplied identifiers and body values.

## Key takeaways

- Frameworks organize HTTP code; they do not remove the need for validation.
- Middleware order and error flow are explicit.
- Design routes and responses consistently.

| Previous: [Chapter 041 - Choose a Node Framework](./041-choose-a-node-framework.md) | [Course home](../README.md) | Next: [Chapter 043 - Add Express Middleware](./043-add-express-middleware.md) |


## References

- [Express getting started](https://expressjs.com/en/starter/hello-world.html)

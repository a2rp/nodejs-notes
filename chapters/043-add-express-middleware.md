# Chapter 043 - Add Express Middleware

| Previous: [Chapter 042 - Build Your First Express App](./042-build-your-first-express-app.md) | [Course home](../README.md) | Next: [Chapter 044 - Design a REST API](./044-design-a-rest-api.md) |

**Section:** Express  
**Prerequisites:** Node.js modules, HTTP basics, and asynchronous JavaScript  
**Core idea:** Middleware runs during the request-response cycle and can inspect, transform, end, or pass control onward.

## How to think about it

Middleware order matters. A parser should run before routes that read the parsed body. Call next to continue, end the response, or pass an error to error-handling middleware. Avoid calling next after sending a response.

## Example

~~~js
import express from "express";

const app = express();
app.use(express.json());

app.use((request, response, next) => {
  request.receivedAt = new Date();
  next();
});

app.post("/items", (request, response) => {
  response.status(201).json({ item: request.body, receivedAt: request.receivedAt });
});
~~~

Keep route behavior small and predictable. Separate startup from application construction, validate input before it reaches business logic, and return an appropriate status and response body.

## A second practical example

A useful application has a successful path, a missing-resource path, and an invalid-input path. Add these deliberately instead of relying on incidental framework behavior. Log private diagnostics, but return safe client messages.

## Solved questions

1. **What is the main benefit of this topic?** Middleware runs during the request-response cycle and can inspect, transform, end, or pass control onward.
2. **Why does ordering matter?** Request processing follows registration and control-flow order.
3. **What should an API do with invalid data?** Reject it with a clear client error and avoid performing the operation.

## Exercises with solved answers

### Exercise 1

Why must JSON parsing middleware appear before a route that reads request.body?

**Solution:** Middleware runs in registration order; the parser must populate the body before the route uses it.

### Exercise 2

Name one useful response case to test.

**Solution:** Test a successful request, invalid input, and a missing resource. Verify status and JSON shape.

## Coding challenge: Build a small application feature

Add request timing middleware that adds an X-Response-Time header.

**Solved solution:** Record a start time, register a response finish listener, calculate elapsed milliseconds, and set the header before headers are sent. Keep the implementation robust if response ends early.

## Common mistakes

- Putting middleware after the route that depends on it.
- Sending multiple responses or forgetting to finish a request.
- Trusting client-supplied identifiers and body values.

## Key takeaways

- Frameworks organize HTTP code; they do not remove the need for validation.
- Middleware order and error flow are explicit.
- Design routes and responses consistently.

| Previous: [Chapter 042 - Build Your First Express App](./042-build-your-first-express-app.md) | [Course home](../README.md) | Next: [Chapter 044 - Design a REST API](./044-design-a-rest-api.md) |


## References

- [Express middleware guide](https://expressjs.com/en/guide/using-middleware.html)

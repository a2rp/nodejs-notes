# Chapter 044 - Design a REST API

| Previous: [Chapter 043 - Add Express Middleware](./043-add-express-middleware.md) | [Course home](../README.md) | Next: [Chapter 045 - Protect an API with Authentication](./045-protect-an-api-with-authentication.md) |

**Section:** Express  
**Prerequisites:** Node.js modules, HTTP basics, and asynchronous JavaScript  
**Core idea:** A REST-style API models resources with URLs and uses HTTP methods and status codes to express actions and outcomes.

## How to think about it

Use nouns for resource paths, plural collection names, predictable status codes, and consistent JSON shapes. Validate path parameters and body fields. Use pagination for large collections and do not confuse authentication with authorization.

## Example

~~~js
app.get("/api/tasks", listTasks);
app.get("/api/tasks/:id", getTask);
app.post("/api/tasks", createTask);
app.patch("/api/tasks/:id", updateTask);
app.delete("/api/tasks/:id", deleteTask);
~~~

Keep route behavior small and predictable. Separate startup from application construction, validate input before it reaches business logic, and return an appropriate status and response body.

## A second practical example

A useful application has a successful path, a missing-resource path, and an invalid-input path. Add these deliberately instead of relying on incidental framework behavior. Log private diagnostics, but return safe client messages.

## Solved questions

1. **What is the main benefit of this topic?** A REST-style API models resources with URLs and uses HTTP methods and status codes to express actions and outcomes.
2. **Why does ordering matter?** Request processing follows registration and control-flow order.
3. **What should an API do with invalid data?** Reject it with a clear client error and avoid performing the operation.

## Exercises with solved answers

### Exercise 1

What status should indicate a successfully created resource?

**Solution:** 201 Created, commonly with the created representation and optionally a Location header.

### Exercise 2

Name one useful response case to test.

**Solution:** Test a successful request, invalid input, and a missing resource. Verify status and JSON shape.

## Coding challenge: Build a small application feature

Design endpoints for listing, viewing, creating, updating, and deleting books.

**Solved solution:** Use GET /api/books, GET /api/books/:id, POST /api/books, PATCH or PUT /api/books/:id, and DELETE /api/books/:id. Specify validation and 404 behavior.

## Common mistakes

- Putting middleware after the route that depends on it.
- Sending multiple responses or forgetting to finish a request.
- Trusting client-supplied identifiers and body values.

## Key takeaways

- Frameworks organize HTTP code; they do not remove the need for validation.
- Middleware order and error flow are explicit.
- Design routes and responses consistently.

| Previous: [Chapter 043 - Add Express Middleware](./043-add-express-middleware.md) | [Course home](../README.md) | Next: [Chapter 045 - Protect an API with Authentication](./045-protect-an-api-with-authentication.md) |


## References

- [HTTP request methods](https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods)

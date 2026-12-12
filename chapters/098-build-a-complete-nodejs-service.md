# Chapter 098 - Build a Complete Node.js Service

| Previous: [Chapter 097 - Compress Data with Zlib](./097-compress-data-with-zlib.md) | [Course home](../README.md) | Next: [Chapter 099 - Start with Raspberry Pi Projects](./099-start-raspberry-pi-projects.md) |

**Section:** Projects  
**Prerequisites:** Streams, HTTP, and asynchronous error handling  
**Core idea:** A production-shaped service combines routing, validation, persistence, errors, tests, and operations.

## How it works

Keep layers focused: route handles HTTP, service applies business rules, repository handles persistence. Add centralized error mapping, authentication, structured logs, health checks, tests, migrations, and graceful shutdown. Document how to configure and run the service.

## Example

~~~js
// Route behavior should delegate to a service.
app.post("/api/tasks", async (request, response, next) => {
  try {
    const input = validateTask(request.body);
    const task = await taskService.create(input, request.user.id);
    response.status(201).json(task);
  } catch (error) {
    next(error);
  }
});
~~~

Before using this pattern in a service, define input limits, cleanup behavior, timeouts, and a safe failure response. Test it with the same class of data and deployment path expected in practice.

## A second practical pattern

Wrap the operation in a function that accepts explicit inputs. Keep secrets and protocol details in protected configuration. Add a test for normal input and for a connection or stream failure.

## Solved questions

1. **What does this topic provide?** A production-shaped service combines routing, validation, persistence, errors, tests, and operations.
2. **What must be explicit for reliable behavior?** Framing or validation, timeouts, resource limits, and cleanup.
3. **How should the example be tested?** Exercise the normal path, invalid data, and a failed or closed resource.

## Exercises with solved answers

### Exercise 1

Why separate route, service, and repository responsibilities?

**Solution:** Each layer has a focused job, making behavior easier to test and change.

### Exercise 2

Name a limitation or risk.

**Solution:** CPU cost, untrusted data expansion, partial network messages, or missing cleanup, depending on the topic.

## Coding challenge: Add a robust feature

Plan a small task API from local setup through deployment.

**Solved solution:** Create a package and config validator, routes with schema validation, service methods, a parameterized repository, unit and integration tests, safe error middleware, health endpoints, logs, and a deployment checklist.

## Common mistakes

- Disabling TLS verification to bypass a certificate error.
- Treating TCP chunk boundaries as message boundaries.
- Decompressing unbounded untrusted data.
- Mixing HTTP, business, and persistence logic in one handler.

## Key takeaways

- Keep low-level protocols bounded and explicitly framed.
- Use streams and pipeline for large data.
- Build complete services from testable layers with safe operations.

| Previous: [Chapter 097 - Compress Data with Zlib](./097-compress-data-with-zlib.md) | [Course home](../README.md) | Next: [Chapter 099 - Start with Raspberry Pi Projects](./099-start-raspberry-pi-projects.md) |


## References

- [Node.js documentation](https://nodejs.org/docs/latest/api/)

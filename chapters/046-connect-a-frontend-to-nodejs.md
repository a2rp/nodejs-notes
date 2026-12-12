# Chapter 046 - Connect a Frontend to Node.js

| Previous: [Chapter 045 - Protect an API with Authentication](./045-protect-an-api-with-authentication.md) | [Course home](../README.md) | Next: [Chapter 047 - Connect Node.js to MySQL](./047-connect-nodejs-to-mysql.md) |

**Section:** Full-stack flow  
**Prerequisites:** Express routes, HTTP, and asynchronous functions  
**Core idea:** A frontend sends HTTP requests to a backend API, which validates data and returns structured responses.

## How it works

Keep UI rendering separate from server-side validation and data access. A browser request can fail from network issues, authorization, or server errors; check response.ok. Configure cross-origin access narrowly when frontend and API origins differ. Never place server secrets in browser code.

## Example: a focused pattern

~~~js
async function loadTasks() {
  const response = await fetch("/api/tasks");
  if (!response.ok) {
    throw new Error("Request failed with status " + response.status);
  }
  return response.json();
}

loadTasks()
  .then(tasks => console.log(tasks))
  .catch(error => console.error(error.message));
~~~

Keep secrets on the server, bind user-provided values safely, and ensure every asynchronous failure reaches an error handler. Separate application setup from listening so routes can be tested.

## Another practical example

Add a route or helper that returns a predictable JSON shape and status. Test successful input, missing data, invalid input, and permission failure. Do not expose stack traces or credentials to the client.

## Solved questions

1. **What is the purpose of this chapter's topic?** A frontend sends HTTP requests to a backend API, which validates data and returns structured responses.
2. **What should never be trusted without checking?** Client-provided identity, identifiers, and data.
3. **Where should credentials live?** In protected server-side configuration, not browser code or source control.

## Exercises with solved answers

### Exercise 1

Why must a browser application not contain a database password?

**Solution:** Browser code is delivered to users and can be inspected. Keep credentials on the server.

### Exercise 2

Name one case to test beyond the happy path.

**Solution:** Test a missing record, rejected permission, malformed data, or unavailable dependency, then confirm safe status and response behavior.

## Coding challenge: Build a safe feature

Build a frontend function that submits a new task and displays validation errors.

**Solved solution:** Send JSON with fetch using POST and a content-type header, check response.ok, parse the JSON error body, and render messages as text rather than injecting untrusted HTML.

## Common mistakes

- Sending secrets to browser code.
- Concatenating client values into SQL.
- Confusing authentication with authorization.
- Failing to close connections or handle promise rejections.

## Key takeaways

- Validate and authorize on the server.
- Parameterize database values and restrict credentials.
- Keep route behavior testable and errors safe.

| Previous: [Chapter 045 - Protect an API with Authentication](./045-protect-an-api-with-authentication.md) | [Course home](../README.md) | Next: [Chapter 047 - Connect Node.js to MySQL](./047-connect-nodejs-to-mysql.md) |


## References

- [CORS guide](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS)

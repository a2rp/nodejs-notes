# Chapter 045 - Protect an API with Authentication

| Previous: [Chapter 044 - Design a REST API](./044-design-a-rest-api.md) | [Course home](../README.md) | Next: [Chapter 046 - Connect a Frontend to Node.js](./046-connect-a-frontend-to-nodejs.md) |

**Section:** Express and API design  
**Prerequisites:** Express routes, HTTP, and asynchronous functions  
**Core idea:** Authentication establishes who is making a request; authorization decides what that identity may do.

## How it works

Do not trust an identity sent in a plain request body. Verify a session or token with a maintained authentication strategy, store secrets outside source control, enforce authorization on every protected resource, and return 401 for unauthenticated requests or 403 when identity lacks permission.

## Example: a focused pattern

~~~js
function requireUser(request, response, next) {
  const user = request.user;
  if (!user) {
    return response.status(401).json({ error: "Sign in required" });
  }
  next();
}

app.get("/api/profile", requireUser, (request, response) => {
  response.json({ id: request.user.id });
});
~~~

Keep secrets on the server, bind user-provided values safely, and ensure every asynchronous failure reaches an error handler. Separate application setup from listening so routes can be tested.

## Another practical example

Add a route or helper that returns a predictable JSON shape and status. Test successful input, missing data, invalid input, and permission failure. Do not expose stack traces or credentials to the client.

## Solved questions

1. **What is the purpose of this chapter's topic?** Authentication establishes who is making a request; authorization decides what that identity may do.
2. **What should never be trusted without checking?** Client-provided identity, identifiers, and data.
3. **Where should credentials live?** In protected server-side configuration, not browser code or source control.

## Exercises with solved answers

### Exercise 1

A signed-in user requests another user's private record. Is that authentication or authorization?

**Solution:** Authorization. The server must check whether this authenticated identity may access that specific record.

### Exercise 2

Name one case to test beyond the happy path.

**Solution:** Test a missing record, rejected permission, malformed data, or unavailable dependency, then confirm safe status and response behavior.

## Coding challenge: Build a safe feature

Design a route guard for an authenticated user's own task records.

**Solved solution:** Verify the session or token, load the task by identifier, compare its owner id to the authenticated user id, and return 404 or 403 according to the application's disclosure policy.

## Common mistakes

- Sending secrets to browser code.
- Concatenating client values into SQL.
- Confusing authentication with authorization.
- Failing to close connections or handle promise rejections.

## Key takeaways

- Validate and authorize on the server.
- Parameterize database values and restrict credentials.
- Keep route behavior testable and errors safe.

| Previous: [Chapter 044 - Design a REST API](./044-design-a-rest-api.md) | [Course home](../README.md) | Next: [Chapter 046 - Connect a Frontend to Node.js](./046-connect-a-frontend-to-nodejs.md) |


## References

- [OWASP REST Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/REST_Security_Cheat_Sheet.html)

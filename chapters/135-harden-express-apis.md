# Chapter 135 - Harden Express APIs with Validation and Rate Limits

| Previous: [Chapter 134 - Follow a Node.js Study Plan](./134-follow-a-nodejs-study-plan.md) | [Course home](../README.md) | Next: [Chapter 136 - Queue Background Jobs and Cache Results](./136-queue-background-jobs-and-cache-results.md) |

**Section:** Express and production security  
**Prerequisites:** Express routes, middleware, HTTP status codes, and basic authentication  
**Core idea:** Treat every request as untrusted, accept only the data your API expects, and limit how much work a client can make the server perform.

## 1. Validate at the server boundary

Browser validation improves user experience, but it is not a security boundary. A caller can send requests directly. Validate type, size, shape, and allowed values before using request data. Reject invalid input with a clear `400 Bad Request` response; do not silently turn malformed input into a different valid value.

```js
function validateNewTask(body) {
  if (!body || typeof body !== "object" || Array.isArray(body)) {
    return { error: "Send a JSON object." };
  }

  if (typeof body.title !== "string") {
    return { error: "title must be text." };
  }

  const title = body.title.trim();
  if (title.length < 1 || title.length > 120) {
    return { error: "title must contain 1 to 120 characters." };
  }

  return { value: { title } };
}
```

Allow-list validation is easier to reason about than trying to blacklist every bad value. For example, if `status` can only be `open` or `done`, check those two values explicitly. For complex nested payloads, use a maintained schema-validation package and keep the schema near the route or data model.

## 2. Add security headers and request limits

Security headers reduce browser-side attack opportunities. Helmet is common Express middleware for setting a set of security-related headers. It complements input validation; it does not replace authorization, output encoding, or safe database queries.

```js
import express from "express";
import helmet from "helmet";

const app = express();

app.disable("x-powered-by");
app.use(helmet());
app.use(express.json({ limit: "32kb" }));
```

An explicit body limit prevents a small JSON endpoint from accepting unexpectedly large payloads. Pick limits based on the actual feature. If an endpoint accepts file uploads, configure that upload path separately and enforce file size and type constraints there.

## 3. Configure CORS deliberately

Cross-Origin Resource Sharing (CORS) tells browsers which web origins may read a response. It is not authentication: scripts, command-line clients, and other servers are not controlled by browser CORS checks. Do not use CORS as a substitute for checking the user's identity and permissions.

```js
import cors from "cors";

const allowedOrigins = new Set([
  "https://app.example.test",
  "http://localhost:5173"
]);

app.use(cors({
  origin(origin, callback) {
    // Requests without an Origin header may be command-line or server clients.
    if (!origin || allowedOrigins.has(origin)) return callback(null, true);
    return callback(new Error("Origin is not allowed"));
  },
  methods: ["GET", "POST", "PATCH", "DELETE"],
  allowedHeaders: ["Content-Type", "Authorization"],
  credentials: true
}));
```

When credentials are enabled, use a specific trusted origin rather than `*`. Keep the allow-list in configuration when it differs across environments. Cookie-authenticated browser apps also need an intentional CSRF defense; CORS alone does not prevent every cross-site request scenario.

## 4. Rate-limit costly or sensitive routes

Rate limiting caps repeated requests over a time window. Apply reasonable limits to login, password-reset, search, and other expensive routes. A process-local counter is fine for a single-process exercise, but production systems with multiple instances need a shared store so a client cannot multiply its allowance by reaching different instances.

```js
import rateLimit from "express-rate-limit";

const loginLimiter = rateLimit({
  windowMs: 15 * 60 * 1000,
  limit: 10,
  standardHeaders: "draft-8",
  legacyHeaders: false,
  message: { error: "Too many attempts. Try again later." }
});

app.post("/api/login", loginLimiter, handleLogin);
```

Configure proxy trust carefully when the app is behind a reverse proxy. If the application trusts arbitrary forwarded IP headers, a caller may be able to spoof the address used by an IP-based limiter. Combine IP limits with account-based protections for authentication endpoints.

## 5. Put the pieces together

Install the middleware used by this example in the project with `npm install express helmet cors express-rate-limit`. The route uses an in-memory array only to make the example runnable; a real application should persist records and use a shared rate-limit store when scaled across processes.

```js
import express from "express";
import helmet from "helmet";
import cors from "cors";
import rateLimit from "express-rate-limit";

const app = express();
const tasks = [];
const allowedOrigins = new Set(["http://localhost:5173"]);

function validateNewTask(body) {
  if (!body || typeof body !== "object" || Array.isArray(body)) {
    return { error: "Send a JSON object." };
  }
  if (typeof body.title !== "string") {
    return { error: "title must be text." };
  }
  const title = body.title.trim();
  if (title.length < 1 || title.length > 120) {
    return { error: "title must contain 1 to 120 characters." };
  }
  return { value: { title } };
}

app.disable("x-powered-by");
app.use(helmet());
app.use(express.json({ limit: "32kb" }));
app.use(cors({
  origin(origin, callback) {
    callback(null, !origin || allowedOrigins.has(origin));
  }
}));

const writeLimiter = rateLimit({
  windowMs: 60_000,
  limit: 30,
  standardHeaders: "draft-8",
  legacyHeaders: false
});

app.post("/api/tasks", writeLimiter, (request, response) => {
  const checked = validateNewTask(request.body);
  if (checked.error) {
    return response.status(400).json({ error: checked.error });
  }

  const task = { id: tasks.length + 1, ...checked.value };
  tasks.push(task);
  return response.status(201).json(task);
});

app.get("/api/tasks", (_request, response) => {
  response.json(tasks);
});

app.use((error, _request, response, _next) => {
  // Log an internal error safely; do not expose stack traces to API clients.
  console.error(error.message);
  response.status(500).json({ error: "The request could not be completed." });
});

app.listen(3000, () => console.log("API listening on port 3000"));
```

The middleware order matters: security headers and parsers are registered before routes, and the error handler comes after routes. Authentication and resource-level authorization still belong on routes that expose private data.

## Solved questions

1. **Why is client-side form validation not enough?** A caller can bypass the browser and send a request directly, so the server must validate independently.
2. **Does CORS stop an unauthenticated client from calling an API?** No. CORS is a browser response-reading policy, not an API authentication mechanism.
3. **Why set a JSON body-size limit?** It bounds parsing and memory work for a route that only expects small JSON documents.
4. **Why can an in-memory rate limit fail after horizontal scaling?** Each server process has its own counter, so requests distributed among processes do not share one allowance.
5. **What does Helmet provide?** It sets useful HTTP security headers; it does not validate input or decide whether a user may access a record.

## Exercises with solved answers

### Exercise 1

A task API accepts `title` and `isAdmin` from the request body. Which values should the create route use?

**Solution:** Validate and use only the expected `title` field. Do not accept client-supplied privilege fields such as `isAdmin`; derive permissions from the authenticated server-side identity.

### Exercise 2

An app uses credentialed CORS and responds with `Access-Control-Allow-Origin: *`. What should change?

**Solution:** Use an explicit allow-list of trusted origins. Credentialed browser requests require a specific origin, and the origin should be checked against configuration.

### Exercise 3

Where should a strict rate limit be applied first in a beginner project?

**Solution:** Apply a focused limiter to high-risk or expensive routes such as login, password reset, or search. Avoid an overly strict global limit that blocks normal static assets and routine reads.

## Coding challenge: Build a guarded task endpoint

Create `POST /api/tasks` so it accepts only a JSON object with a trimmed title of 1–120 characters, returns `400` for invalid values, returns `201` for a new task, sets security headers, limits JSON request bodies, and applies a rate limit to writes.

**Solved solution:** The combined Express example above satisfies the challenge: `express.json({ limit: "32kb" })` bounds body parsing, Helmet sets headers, `validateNewTask` checks the payload, the route returns `400` or `201`, and `writeLimiter` limits repeated writes. To make it production-ready, persist tasks, authenticate and authorize writes, configure the limiter's shared store, and test both accepted and rejected payloads.

## Common mistakes

- Trusting validation performed only in the browser.
- Treating CORS as login or authorization.
- Allowing arbitrary origins while also allowing credentials.
- Setting no body-size limit on JSON routes.
- Rate-limiting in memory while assuming counters are shared across instances.
- Returning stack traces or database details in public error responses.

## Key takeaways

- Validate request shape, types, ranges, and allowed values on the server.
- Configure headers, body limits, CORS, and rate limits according to the route's purpose.
- Keep authentication and authorization checks separate from browser CORS behavior.
- Use shared infrastructure for limits and state when an app runs in multiple processes.

| Previous: [Chapter 134 - Follow a Node.js Study Plan](./134-follow-a-nodejs-study-plan.md) | [Course home](../README.md) | Next: [Chapter 136 - Queue Background Jobs and Cache Results](./136-queue-background-jobs-and-cache-results.md) |

## References

- [Express production security best practices](https://expressjs.com/en/advanced/best-practice-security.html)

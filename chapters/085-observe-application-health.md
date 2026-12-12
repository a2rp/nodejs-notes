# Chapter 085 - Observe Application Health

| Previous: [Chapter 084 - Add Structured Logging](./084-add-structured-logging.md) | [Course home](../README.md) | Next: [Chapter 086 - Measure Node.js Performance](./086-measure-nodejs-performance.md) |

**Section:** Deployment and operations  
**Prerequisites:** Node.js server, environment configuration, and basic HTTP  
**Core idea:** Observability uses logs, metrics, and traces to explain what a service is doing and why.

## How it works

Liveness asks whether the process should remain running; readiness asks whether it should receive traffic. Track request rate, error rate, latency, saturation, and dependency health. Avoid exposing detailed internal state in unauthenticated health responses.

## Example

~~~js
const startedAt = Date.now();

app.get("/health/live", (req, res) => {
  res.json({ status: "alive" });
});

app.get("/health/ready", async (req, res) => {
  const databaseReady = await checkDatabase();
  res.status(databaseReady ? 200 : 503)
    .json({ status: databaseReady ? "ready" : "not-ready" });
});
~~~

Make operational behavior explicit: define what the service considers healthy, how it reports failure, and how it exits safely. Keep sensitive details out of public responses and logs.

## A second practical pattern

Test the behavior under ordinary load and one failure scenario. Record a baseline before tuning. Use a bounded timeout for dependency checks and avoid work that can grow without limits.

## Solved questions

1. **What is this practice for?** Observability uses logs, metrics, and traces to explain what a service is doing and why.
2. **What should not be exposed?** Credentials, private user data, stack traces, and infrastructure details.
3. **How should a performance or reliability change be judged?** Compare measured behavior against a baseline and verify the relevant user-facing outcome.

## Exercises with solved answers

### Exercise 1

What should a readiness check do when the database is unavailable?

**Solution:** Return a non-success status so the orchestrator can stop routing traffic until the service is ready.

### Exercise 2

Name one useful operational signal.

**Solution:** Request latency, error rate, CPU/memory usage, queue depth, or dependency availability, depending on the service.

## Coding challenge: Improve service operations

Design health indicators for an API with a database and queue.

**Solved solution:** Separate liveness from readiness, check only critical dependencies for readiness with bounded timeouts, and expose metrics for latency, errors, queue depth, and saturation.

## Common mistakes

- Running privileged or unmaintained deployment images.
- Logging secrets or entire payloads.
- Confusing liveness with readiness.
- Optimizing without a representative measurement.

## Key takeaways

- Deploy reproducibly with least privilege.
- Use logs, metrics, and traces with privacy in mind.
- Measure real bottlenecks before changing code.

| Previous: [Chapter 084 - Add Structured Logging](./084-add-structured-logging.md) | [Course home](../README.md) | Next: [Chapter 086 - Measure Node.js Performance](./086-measure-nodejs-performance.md) |


## References

- [Diagnostics Channel API](https://nodejs.org/api/diagnostics_channel.html)

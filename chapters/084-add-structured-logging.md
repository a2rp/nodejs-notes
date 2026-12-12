# Chapter 084 - Add Structured Logging

| Previous: [Chapter 083 - Deploy a Modern Node.js App](./083-deploy-a-modern-nodejs-app.md) | [Course home](../README.md) | Next: [Chapter 085 - Observe Application Health](./085-observe-application-health.md) |

**Section:** Deployment and operations  
**Prerequisites:** Node.js server, environment configuration, and basic HTTP  
**Core idea:** Structured logs are machine-readable records that make events searchable and diagnosable.

## How it works

Include timestamp, severity, request id, event name, and relevant safe fields. Redact credentials, tokens, and personal data. Use consistent levels, avoid logging entire request bodies, and ensure one malformed value cannot break request handling.

## Example

~~~js
function log(level, message, fields = {}) {
  const record = {
    time: new Date().toISOString(),
    level,
    message,
    ...fields
  };
  process.stdout.write(JSON.stringify(record) + "\n");
}

log("info", "request completed", { requestId: "r-17", status: 200 });
~~~

Make operational behavior explicit: define what the service considers healthy, how it reports failure, and how it exits safely. Keep sensitive details out of public responses and logs.

## A second practical pattern

Test the behavior under ordinary load and one failure scenario. Record a baseline before tuning. Use a bounded timeout for dependency checks and avoid work that can grow without limits.

## Solved questions

1. **What is this practice for?** Structured logs are machine-readable records that make events searchable and diagnosable.
2. **What should not be exposed?** Credentials, private user data, stack traces, and infrastructure details.
3. **How should a performance or reliability change be judged?** Compare measured behavior against a baseline and verify the relevant user-facing outcome.

## Exercises with solved answers

### Exercise 1

What fields help correlate logs from one request?

**Solution:** A request or trace id, timestamp, service name, and consistent event field.

### Exercise 2

Name one useful operational signal.

**Solution:** Request latency, error rate, CPU/memory usage, queue depth, or dependency availability, depending on the service.

## Coding challenge: Improve service operations

Add an error logger that records an error name and message but never a token.

**Solved solution:** Build a whitelist of safe fields from the error and request context, redact secret-like keys, serialize one JSON record, and do not include headers or bodies by default.

## Common mistakes

- Running privileged or unmaintained deployment images.
- Logging secrets or entire payloads.
- Confusing liveness with readiness.
- Optimizing without a representative measurement.

## Key takeaways

- Deploy reproducibly with least privilege.
- Use logs, metrics, and traces with privacy in mind.
- Measure real bottlenecks before changing code.

| Previous: [Chapter 083 - Deploy a Modern Node.js App](./083-deploy-a-modern-nodejs-app.md) | [Course home](../README.md) | Next: [Chapter 085 - Observe Application Health](./085-observe-application-health.md) |


## References

- [Pino documentation](https://getpino.io/#/)

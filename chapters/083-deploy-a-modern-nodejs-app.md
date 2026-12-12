# Chapter 083 - Deploy a Modern Node.js App

| Previous: [Chapter 082 - Secure a Node.js Application](./082-secure-a-nodejs-application.md) | [Course home](../README.md) | Next: [Chapter 084 - Add Structured Logging](./084-add-structured-logging.md) |

**Section:** Deployment and operations  
**Prerequisites:** Node.js server, environment configuration, and basic HTTP  
**Core idea:** A deployable Node app needs a reproducible build, runtime configuration, health checks, and a safe shutdown path.

## How it works

Build an immutable artifact, use a supported runtime line, run as a non-root user, and exclude local secrets and development files. Provide readiness and liveness behavior, resource limits, logs, and graceful termination. Keep deployment credentials outside the image.

## Example

~~~dockerfile
FROM node:24-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --omit=dev
COPY --chown=node:node . .
ENV NODE_ENV=production
USER node
EXPOSE 3000
CMD ["node", "src/server.js"]
~~~

Make operational behavior explicit: define what the service considers healthy, how it reports failure, and how it exits safely. Keep sensitive details out of public responses and logs.

## A second practical pattern

Test the behavior under ordinary load and one failure scenario. Record a baseline before tuning. Use a bounded timeout for dependency checks and avoid work that can grow without limits.

## Solved questions

1. **What is this practice for?** A deployable Node app needs a reproducible build, runtime configuration, health checks, and a safe shutdown path.
2. **What should not be exposed?** Credentials, private user data, stack traces, and infrastructure details.
3. **How should a performance or reliability change be judged?** Compare measured behavior against a baseline and verify the relevant user-facing outcome.

## Exercises with solved answers

### Exercise 1

Why run the application as a non-root user?

**Solution:** A compromised process has fewer privileges and less ability to alter the host or container.

### Exercise 2

Name one useful operational signal.

**Solution:** Request latency, error rate, CPU/memory usage, queue depth, or dependency availability, depending on the service.

## Coding challenge: Improve service operations

Create a production deployment checklist.

**Solved solution:** Build reproducibly, install production dependencies from the lockfile, configure secrets securely, run as non-root, expose only needed ports, add health checks, graceful shutdown, logging, resource limits, and rollback.

## Common mistakes

- Running privileged or unmaintained deployment images.
- Logging secrets or entire payloads.
- Confusing liveness with readiness.
- Optimizing without a representative measurement.

## Key takeaways

- Deploy reproducibly with least privilege.
- Use logs, metrics, and traces with privacy in mind.
- Measure real bottlenecks before changing code.

| Previous: [Chapter 082 - Secure a Node.js Application](./082-secure-a-nodejs-application.md) | [Course home](../README.md) | Next: [Chapter 084 - Add Structured Logging](./084-add-structured-logging.md) |


## References

- [Node.js production best practices](https://nodejs.org/en/learn/getting-started/security-best-practices)

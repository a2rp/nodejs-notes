# Chapter 136 - Queue Background Jobs and Cache Results

| Previous: [Chapter 135 - Harden Express APIs with Validation and Rate Limits](./135-harden-express-apis.md) | [Course home](../README.md) | Next: [Chapter 137 - Use Database Transactions and Migrations](./137-use-database-transactions-and-migrations.md) |

**Section:** Production operations and performance  
**Prerequisites:** Express routes, asynchronous functions, databases, and basic deployment concepts  
**Core idea:** Move slow work into a durable queue, and reuse results safely with a cache when repeated reads are expensive.

## 1. When should work go into a queue?

A request handler should finish quickly. Sending an email, generating a report, resizing an image, or processing a large import may take longer than a user should wait. A background queue lets the API accept the request, record the work, and return a job identifier. A separate worker processes the job.

```text
Client -> API -> Queue -> Worker -> Email provider / database / file store
                  ^             |
                  |--- status ---|
```

An in-memory array is not a durable queue: a restart loses pending work, and multiple server processes do not share the same array. A real queue uses shared storage so producers and workers can run independently.

## 2. Add a job to a durable queue

BullMQ uses Redis to store jobs and coordinate workers. Install the packages with `npm install bullmq ioredis`. Keep the Redis connection settings in protected environment configuration in a deployed app.

```js
// email-queue.js
import { Queue } from "bullmq";

const connection = {
  host: process.env.REDIS_HOST ?? "127.0.0.1",
  port: Number(process.env.REDIS_PORT ?? 6379)
};

export const emailQueue = new Queue("email", { connection });

export async function queueWelcomeEmail(user) {
  return emailQueue.add(
    "welcome",
    { userId: user.id, email: user.email },
    {
      attempts: 4,
      backoff: { type: "exponential", delay: 1_000 },
      removeOnComplete: 500,
      removeOnFail: 1_000
    }
  );
}
```

The API can respond with `202 Accepted` after the job is recorded. A status endpoint can use the returned job id to report whether work is waiting, active, completed, or failed. Do not put unnecessary private data or secrets in job payloads; prefer stable identifiers and load current records in the worker.

## 3. Process jobs in a worker

Run workers as a separate process or service. A retry helps with temporary outages, but it can also repeat a job. Design handlers to be idempotent: processing the same job twice should not send duplicate value or corrupt state.

```js
// email-worker.js
import { Worker } from "bullmq";

const connection = {
  host: process.env.REDIS_HOST ?? "127.0.0.1",
  port: Number(process.env.REDIS_PORT ?? 6379)
};

const worker = new Worker("email", async (job) => {
  if (job.name !== "welcome") {
    throw new Error(`Unknown job type: ${job.name}`);
  }

  // Load the user by job.data.userId and call a mail provider here.
  // Use a unique business key or provider idempotency key to avoid duplicates.
  console.log(`Send welcome message to user ${job.data.userId}`);
}, { connection, concurrency: 5 });

worker.on("completed", (job) => console.log(`Completed ${job.id}`));
worker.on("failed", (job, error) => {
  console.error(`Job ${job?.id ?? "unknown"} failed: ${error.message}`);
});

async function stop() {
  await worker.close();
  process.exit(0);
}

process.on("SIGTERM", stop);
process.on("SIGINT", stop);
```

Retries should be bounded. After a job exhausts its attempts, alert an operator and decide whether to repair and retry or discard it. Do not retry permanent failures such as invalid user input forever. Add timeouts, concurrency limits, and queue-depth monitoring so a growing backlog is visible.

## 4. Cache repeat reads with cache-aside

Cache-aside is a simple pattern: check the cache first; on a miss, read the database, save the result with a time-to-live (TTL), and return it. A TTL bounds how long stale data can remain when an update path forgets to invalidate the cache.

```js
import { createClient } from "redis";

const cache = createClient({ url: process.env.REDIS_URL ?? "redis://127.0.0.1:6379" });
cache.on("error", (error) => console.error("Cache connection error", error.message));
await cache.connect();

async function getProduct(productId, database) {
  const key = `product:${productId}`;
  const cached = await cache.get(key);
  if (cached !== null) return JSON.parse(cached);

  const product = await database.findProductById(productId);
  if (product === null) return null;

  await cache.set(key, JSON.stringify(product), { EX: 60 });
  return product;
}
```

Install the Redis client with `npm install redis`. Store only data that is safe to reuse for the key. If the response depends on the current user, include the relevant user or permission scope in the key, or do not cache that response.

## 5. Keep cached values correct

When a write changes a product, invalidate its cached representation after the database write succeeds:

```js
async function updateProduct(productId, changes, database, cache) {
  const updated = await database.updateProduct(productId, changes);
  await cache.del(`product:${productId}`);
  return updated;
}
```

Cache invalidation is a consistency decision. If deletion fails after the database update, the old entry can remain until its TTL expires. For important data, log the failure and consider an outbox or versioned cache key. Avoid caching secrets, authorization decisions for too long, or rapidly changing records without a clear freshness rule.

Common cache hazards include cache stampedes (many callers recompute the same expired value), unbounded key growth, huge values, and storing one user's result under another user's key. Use TTLs, size limits, request coalescing where needed, and keys that include every input affecting the result.

## 6. Decide what should be queued and cached

Queue side effects that may safely happen after the response, such as notifications or exports. Keep immediate validation, authorization, and database writes needed to accept the request in the request path. Cache deterministic reads that are expensive and repeated. Do not cache every query: measure the bottleneck and define how fresh each result must be.

| Need | Use | Important question |
|---|---|---|
| Slow side effect | Background queue | Can the action be retried without duplicate effects? |
| Repeated expensive read | Cache | How stale may the result be? |
| Long-running report | Queue plus status endpoint | How will the caller learn the result? |
| User-specific response | Usually no shared cache | Is the key scoped to the user's permissions? |

## Solved questions

1. **Why use a durable queue instead of an in-memory array?** A durable shared queue can survive process restarts and coordinate separate producers and workers.
2. **What does idempotent job handling mean?** Repeating the same job does not cause an unintended duplicate effect or inconsistent state.
3. **What is cache-aside?** Read the cache first, load the source on a miss, store it with a TTL, and return the value.
4. **Why use a TTL if writes invalidate cache keys?** A TTL limits staleness when invalidation is missed or fails.
5. **Why should a user-specific cache include the user scope?** Without it, one user's response may be returned to another user.

## Exercises with solved answers

### Exercise 1

A request sends an invoice email, then the mail provider times out. What design makes retries safer?

**Solution:** Queue the email job with bounded retries and backoff. Give the business action a stable idempotency key or record a unique notification event so a retry does not send a duplicate invoice email.

### Exercise 2

A product cache uses `product:42`, but the response includes a private wholesale price that differs by customer. What is wrong?

**Solution:** The key omits customer authorization scope. Include the customer or pricing group in the key after checking access, or avoid caching that personalized response.

### Exercise 3

The job queue's waiting count rises every hour. Name two useful next steps.

**Solution:** Inspect worker errors and throughput, then compare arrival rate with processing capacity. Add safe worker concurrency or more workers only after checking database/provider limits; alert on queue age and retry failures.

## Coding challenge: Queue and cache a catalog feature

Design an API that reads product details quickly and schedules a stock-low notification when inventory crosses a threshold.

**Solved solution:** Read product details through cache-aside with a short TTL and include any customer-specific dimensions in the key. On a stock update, commit the database change first, invalidate the product key, and add a notification job only when the stock crosses from above the threshold to at-or-below it. Use a unique job/business key, bounded exponential retries, an idempotent worker, and a monitored failed-job path.

## Common mistakes

- Treating an in-process array or timer as a durable queue.
- Retrying jobs without considering duplicate side effects.
- Putting full user records, credentials, or large blobs into queue payloads.
- Caching data without a TTL or a write invalidation strategy.
- Sharing a cache key across users whose results differ by permissions.
- Increasing worker concurrency without checking downstream capacity.

## Key takeaways

- Queues separate slow work from request handling, but job handlers must tolerate retries.
- Caches trade freshness for speed; define TTL and invalidation behavior deliberately.
- Monitor queue age, failures, cache hit rate, and dependency load.
- Keep job payloads small and cache keys scoped to every input that changes the result.

| Previous: [Chapter 135 - Harden Express APIs with Validation and Rate Limits](./135-harden-express-apis.md) | [Course home](../README.md) | Next: [Chapter 137 - Use Database Transactions and Migrations](./137-use-database-transactions-and-migrations.md) |

## References

- [BullMQ documentation](https://docs.bullmq.io/)

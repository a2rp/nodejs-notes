# Chapter 138 - Profile and Diagnose Node.js Applications

| Previous: [Chapter 137 - Use Database Transactions and Migrations](./137-use-database-transactions-and-migrations.md) | [Course home](../README.md) | Next: [Chapter 139 - Limit Node.js Process Permissions](./139-limit-nodejs-process-permissions.md) |

**Section:** Performance and diagnostics  
**Prerequisites:** Node.js processes, memory basics, asynchronous work, and application logging  
**Core idea:** Capture evidence about CPU, memory, and runtime failures before changing code; profiling helps locate bottlenecks, while diagnostic reports preserve useful state when a process fails.

## 1. Start with a symptom and a baseline

“The app is slow” is not enough to choose a fix. Identify the affected operation, reproduce a representative workload, and record latency, throughput, error rate, CPU, memory, and event-loop delay. Compare the same workload before and after a change.

Ask a few questions first:

- Is one route slow, or is the entire process unresponsive?
- Does memory keep growing after traffic returns to normal?
- Does CPU stay high, or are requests waiting on a database or network service?
- Did the issue begin after a release or data-size change?

Avoid collecting profiles continuously without a reason. Profiling adds overhead and profile files may reveal function names, request paths, or workload details.

## 2. Measure event-loop delay and memory

Use `node:perf_hooks` for measurements and `process.memoryUsage()` for a lightweight memory snapshot. The event loop delay monitor reports time the event loop was unable to run promptly; it does not identify the cause on its own.

```js
import { monitorEventLoopDelay } from "node:perf_hooks";

const loopDelay = monitorEventLoopDelay({ resolution: 20 });
loopDelay.enable();

const timer = setInterval(() => {
  const memory = process.memoryUsage();
  console.log({
    rssMiB: Math.round(memory.rss / 1024 / 1024),
    heapUsedMiB: Math.round(memory.heapUsed / 1024 / 1024),
    eventLoopP99Ms: Number((loopDelay.percentile(99) / 1e6).toFixed(1))
  });
  loopDelay.reset();
}, 10_000);

timer.unref();
```

`rss` includes memory used outside the JavaScript heap, such as native allocations. `heapUsed` describes the currently used JavaScript heap. A single sample is not a leak diagnosis; compare trends under repeatable load and after garbage collection opportunities.

## 3. Capture a CPU profile

The built-in CPU profiler records where JavaScript spends CPU time. Start it around a repeatable workload and inspect the generated profile with a suitable local profiler viewer. Keep profile output outside public/static directories.

```sh
node --cpu-prof --cpu-prof-dir=./diagnostics app.js
```

Use the profile to distinguish a hot loop, expensive serialization, repeated parsing, or CPU-heavy work on the event-loop thread. Optimize the measured hot path, then rerun the same workload. If the work is CPU-bound and must run in parallel, consider a worker-thread pool after measuring data-transfer and scheduling costs.

## 4. Capture heap profiles and snapshots carefully

A heap profile can help identify which allocation sites account for memory growth:

```sh
node --heap-prof --heap-prof-dir=./diagnostics app.js
```

A heap snapshot is a point-in-time view of objects retaining memory. It can pause the process and require memory around twice the current heap size while being created. Capture snapshots in a controlled reproduction or a safe diagnostic instance, not casually on a busy production process.

```js
import { writeHeapSnapshot } from "node:v8";

// Call only from a protected, deliberate diagnostic procedure.
const fileName = writeHeapSnapshot("./diagnostics/heap.heapsnapshot");
console.log(`Snapshot written to ${fileName}`);
```

Heap snapshots can contain strings and object data from memory, including personal information or secrets. Restrict access, encrypt storage where appropriate, set retention limits, and delete snapshots when the investigation ends. Never expose an unauthenticated web route that creates or downloads snapshots.

## 5. Write a diagnostic report

Node.js can write a structured diagnostic report with JavaScript and native stack traces, heap information, libuv handles, and process/platform details. This can help investigate a fatal failure or a process that will not exit.

```js
import process from "node:process";

function captureReport(reason) {
  const path = process.report.writeReport();
  console.error(`Diagnostic report created after ${reason}: ${path}`);
}

process.on("uncaughtExceptionMonitor", (error, origin) => {
  // Observe the failure for diagnostics; do not swallow it or resume normal work.
  console.error(`Fatal exception (${origin}): ${error.message}`);
  captureReport("uncaught exception");
});
```

For a controlled diagnostic run, reports can also be enabled with runtime options:

```sh
node --report-uncaught-exception --report-on-fatalerror --report-directory=./diagnostics app.js
```

An uncaught exception means process state may be unreliable. Monitoring the failure is not permission to continue serving requests as if nothing happened; let the process terminate and allow a supervisor to restart it after recording useful evidence. Reports may contain environment and system details, so protect and clean up the output directory.

## 6. Use the inspector safely

The inspector can pause execution and evaluate code in the process. That makes it powerful and sensitive. Use it only in a trusted development environment or behind a tightly controlled tunnel. Do not bind it to a public interface or expose it through an untrusted network. Close the inspector when debugging is complete.

```sh
node --inspect app.js
```

Debugger breakpoints can change timing, so do not use a paused debug session to measure production latency. Use profiling tools for performance measurements and the debugger to inspect logic.

## 7. A repeatable diagnostic workflow

1. Record the symptom, affected version, and time window.
2. Reproduce with safe, representative input and define a baseline.
3. Gather low-overhead metrics first: latency, error rate, RSS, heap use, and event-loop delay.
4. Capture a CPU or heap profile only when it can answer a specific question.
5. Protect diagnostic artifacts as sensitive data and set a deletion date.
6. Change one likely cause, rerun the workload, and compare results.
7. Add a regression test or alert for the issue that was found.

## Solved questions

1. **Does high RSS always mean a JavaScript heap leak?** No. RSS also includes native memory, code pages, buffers, and other process memory; compare it with heap metrics and profiles.
2. **What does an event-loop delay measurement tell you?** It shows that callbacks were not able to run promptly, but more evidence is needed to find whether CPU work, blocking I/O, or another cause is responsible.
3. **Why should a heap snapshot be treated as sensitive?** It can contain application objects and strings that include private data or secrets.
4. **Should an app continue normal service after an uncaught exception just because it wrote a report?** No. The report records evidence; a supervisor should restart the process because its state may be inconsistent.
5. **When is a CPU profile more useful than a debugger breakpoint?** When you need to find where execution spends CPU time under a representative workload; breakpoints alter timing and pause execution.

## Exercises with solved answers

### Exercise 1

RSS is rising, but `heapUsed` stays roughly steady. What should you conclude?

**Solution:** Do not call it a JavaScript heap leak yet. Investigate native allocations, buffers, external memory, and workload changes, and compare a profile or memory trend under a repeatable test.

### Exercise 2

An endpoint takes 2 seconds, but CPU remains low while a database query runs. Which tool should you use first?

**Solution:** Measure request spans and database query timing, then inspect query plans and connection-pool waits. A CPU profile is unlikely to explain time spent waiting on the database.

### Exercise 3

Where should production heap snapshots be stored?

**Solution:** In restricted diagnostic storage with encryption/access controls and retention limits, outside public web directories. Remove them when the investigation is complete.

## Coding challenge: Add a protected diagnostic signal

Add a deliberate way for an operator to write a diagnostic report and log lightweight memory information, without adding a public route.

**Solved solution:** Use an internal process signal or protected operational command to call `process.report.writeReport()` and log only selected values from `process.memoryUsage()`. Restrict access to the host/process, store the report in a private directory, avoid capturing secrets in normal logs, and document retention and restart behavior. Do not turn a heap snapshot into an unauthenticated HTTP endpoint.

## Common mistakes

- Optimizing before collecting a baseline.
- Treating one memory reading as proof of a leak.
- Using a debugger pause to measure performance.
- Exposing inspector, reports, or heap snapshots on a public endpoint.
- Keeping diagnostic files indefinitely or in a static directory.
- Catching an uncaught exception and continuing to serve traffic in an unknown state.

## Key takeaways

- Measure the symptom and choose a diagnostic tool that answers a specific question.
- Use profiles to locate CPU and allocation hot spots; compare the same workload before and after changes.
- Diagnostic reports and snapshots can contain sensitive data and need strict access and retention controls.
- Record fatal failures, then restart safely instead of trusting a compromised process state.

| Previous: [Chapter 137 - Use Database Transactions and Migrations](./137-use-database-transactions-and-migrations.md) | [Course home](../README.md) | Next: [Chapter 139 - Limit Node.js Process Permissions](./139-limit-nodejs-process-permissions.md) |

## References

- [Node.js diagnostics](https://nodejs.org/en/learn/diagnostics)

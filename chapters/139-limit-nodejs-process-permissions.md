# Chapter 139 - Limit Node.js Process Permissions

| Previous: [Chapter 138 - Profile and Diagnose Node.js Applications](./138-profile-and-diagnose-nodejs.md) | [Course home](../README.md) | Next: Course complete |

**Section:** Security and production operations  
**Prerequisites:** Node.js processes, file access, network clients, and environment configuration  
**Core idea:** The Node.js Permission Model can limit resources trusted application code may accidentally access, but it is not a sandbox for running hostile code.

## 1. What the Permission Model does

When Node starts with `--permission`, selected capabilities are denied unless explicitly granted. Depending on the Node version and flags, this can restrict filesystem reads/writes, network access, child processes, worker threads, native add-ons, and the inspector. A denied operation fails with an access error.

Think of it as a seat belt for a program: it can reduce accidental access by code you trust. It does **not** guarantee containment of malicious code, and it does not replace operating-system users, containers, virtual machines, or other isolation boundaries. Check the supported options for the exact Node version used by the application before enabling it.

## 2. Start with the smallest required grants

For an app that reads configuration, loads installed packages, writes runtime logs, and makes network requests, a command might look like this:

```sh
node --permission --allow-fs-read=./config --allow-fs-read=./node_modules --allow-fs-write=./runtime-logs --allow-net app.js
```

The entry-point file is included in the read permissions by Node. Add only the directories and capabilities the app actually requires. A dependency may need access to additional files, so test the full application path with the exact production runtime. Avoid broad grants such as `--allow-fs-read=*` or `--allow-fs-write=*` unless there is a deliberate reason and the effect is understood.

The network grant above is broad. If the runtime version and deployment design support narrower network boundaries, use them; otherwise enforce destinations with network policy outside the Node process as well.

## 3. Observe permissions at runtime

With the Permission Model enabled, `process.permission.has()` can check whether a scope is currently granted. Use it for diagnostics or for a deliberate optional feature; do not treat a check-then-use sequence as a replacement for handling an access-denied error.

```js
import process from "node:process";

console.log({
  mayReadFiles: process.permission.has("fs.read"),
  mayWriteFiles: process.permission.has("fs.write"),
  mayUseNetwork: process.permission.has("net"),
  mayStartChildren: process.permission.has("child")
});
```

An application can irreversibly drop a permission after it no longer needs it:

```js
import process from "node:process";
import { readFile } from "node:fs/promises";

const settings = await readFile("./config/settings.json", "utf8");
// After startup configuration is loaded, remove future filesystem reads.
process.permission.drop("fs.read");
console.log(JSON.parse(settings).mode);
```

Dropping a permission affects future permission checks; it does not automatically close file descriptors, sockets, child processes, or workers that are already open. Use this API only when the rest of the process can function without the capability.

## 4. Use audit mode before enforcing

Audit mode reports permission checks that would be denied but allows the operation to continue. It can help discover what the app uses during representative tests. Run the full test suite and realistic startup/jobs before choosing grants; a code path that was not exercised may still need access later.

```sh
node --permission-audit app.js
```

Audit mode is not enforcement: the app can still read, write, or connect while auditing. Do not mistake a clean audit run on a small sample for proof that the grant list is complete or that untrusted code is safe. After reviewing observed needs, test enforce mode in a staging environment.

## 5. Treat limitations as part of the design

The permission system restricts supported Node APIs; it does not control every way an operating system or native component can access a resource. It also has special behavior around startup flags, virtual filesystems, already-open handles, and workers. Third-party code runs with the capabilities granted to the process unless separately isolated.

Use defense in depth:

- Run the app as a dedicated operating-system user with only needed directory access.
- Keep secrets outside the source tree and give the process only the secrets it needs.
- Use container or host network policy to limit destinations when appropriate.
- Keep dependencies reviewed and updated; do not install untrusted packages into a privileged process.
- Separate untrusted plugins or user-supplied code into a stronger isolation boundary.
- Test normal startup, scheduled work, uploads, logging, shutdown, and failure paths in enforce mode.

## 6. A safe rollout checklist

1. List the app's required reads, writes, network access, child processes, and workers.
2. Run a complete test and staging workload in audit mode where available.
3. Add only the smallest required grants and write down why each is needed.
4. Enable enforcement in staging with the intended Node version and deployment settings.
5. Test denied operations, startup, background jobs, health checks, and graceful shutdown.
6. Monitor access-denied failures during a controlled rollout and adjust grants deliberately.
7. Keep operating-system and deployment isolation in place; do not rely on runtime permissions alone for hostile code.

## Solved questions

1. **Does `--permission` make arbitrary untrusted JavaScript safe to execute?** No. It is designed as a seat belt for trusted code and is not a security boundary against malicious code.
2. **What happens when code tries an operation without a required grant?** In enforcement mode, Node denies the supported operation and raises an access-denied error.
3. **What is the purpose of audit mode?** It records permission checks that would be denied while allowing execution to continue, helping discover required grants before enforcement.
4. **Does dropping filesystem access close files already opened by the process?** No. Existing handles and resources need to be closed separately.
5. **Why test with the same Node version as production?** Permission options and behavior are runtime features; the exact supported grants and constraints can vary by Node version.

## Exercises with solved answers

### Exercise 1

A log-processing service reads `./input`, writes `./output`, and does not call remote APIs. What is the least-privilege direction?

**Solution:** Grant read access only to the input area and write access only to the output area. Do not grant network access unless a later requirement needs it. Include module/config reads that the app genuinely needs and validate the exact runtime in tests.

### Exercise 2

Audit mode reported no blocked file access in a short smoke test. Can you safely deploy with no filesystem grants?

**Solution:** Not yet. The smoke test may have skipped startup, scheduled tasks, error handling, or rare file paths. Run representative tests and staging workloads, then enforce the smallest observed grants and monitor failures.

### Exercise 3

Your process executes customer-provided JavaScript and uses `--permission`. Is that sufficient isolation?

**Solution:** No. Use a stronger boundary such as a separate restricted process/container or an appropriate sandbox architecture, plus operating-system controls. The runtime Permission Model is not designed to contain hostile code.

## Coding challenge: Restrict a file-processing CLI

Design a command that reads JSON files from `./input`, writes reports to `./reports`, and cannot spawn child processes or access the network.

**Solved solution:** On a Node release that supports the Permission Model, start the CLI with `--permission`, grant read access to the input and required module/config paths, and grant write access only to the reports directory. Do not pass `--allow-net` or `--allow-child-process`. Run the complete CLI test suite in audit mode first, then enforce the grants in staging. Keep the operating-system account restricted and verify no dependency requires broader access.

## Common mistakes

- Calling the Permission Model a sandbox for malicious code.
- Granting full filesystem or network access because a test initially failed.
- Enabling audit mode and assuming it blocks the operation.
- Forgetting that imported dependencies inherit the process's grants.
- Dropping a permission while leaving an already-open resource available.
- Enabling enforcement without testing scheduled or failure-handling paths.

## Key takeaways

- Start with narrow grants and verify them against a realistic workload.
- Audit mode observes; enforcement mode denies unsupported access.
- Permission checks complement operating-system isolation; they do not replace it.
- Test and document the exact runtime version, grants, and recovery behavior.

| Previous: [Chapter 138 - Profile and Diagnose Node.js Applications](./138-profile-and-diagnose-nodejs.md) | [Course home](../README.md) | Next: Course complete |

## References

- [Node.js permission model](https://nodejs.org/api/permissions.html)

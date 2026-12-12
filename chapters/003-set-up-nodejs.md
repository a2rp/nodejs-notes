# Chapter 003 - Set Up Node.js

| Previous: [Chapter 002](./002-understand-nodejs.md) | [Course home](../README.md) | Next: [Chapter 004 - Understand JavaScript Requirements](./004-understand-javascript-requirements.md) |

**Section:** Foundations  
**Prerequisites:** Chapters 001-002  
**Core idea:** Install a supported Node.js LTS release, verify the runtime and package manager, and run a script from a project folder.

## Verify the installation

~~~sh
node --version
npm --version
~~~

The Node command runs JavaScript. npm manages project packages and scripts. These tools have separate version numbers.

## Run a first file

Create hello.js:

~~~js
console.log("Node setup works");
console.log("Runtime:", process.version);
~~~

Run it from that folder:

~~~sh
node hello.js
~~~

Expected output includes the message and a version such as v26.x. The exact patch version changes over time.

## Make a tiny project

~~~text
hello-node/
  hello.js
~~~

Keep the example minimal until dependencies are needed. Use the same runtime version in local practice and later deployment.

## Quick questions with solved answers

1. **What checks Node's version?** node --version.
2. **What runs hello.js?** node hello.js.
3. **Why use a supported LTS release?** It is a stable, maintained baseline for learning and applications.

## Exercises with solved answers

### Exercise 1: Print a setup message

**Solution:**

~~~js
console.log("My Node environment is ready");
~~~

### Exercise 2: Print Node and V8 versions

**Solution:**

~~~js
console.log(process.version);
console.log(process.versions.v8);
~~~

## Coding challenge: Create a setup check

Write a script that prints the operating platform, Node version, and working directory.

**Solved solution:**

~~~js
console.log("Platform:", process.platform);
console.log("Node:", process.version);
console.log("Folder:", process.cwd());
~~~

## Common mistakes

- Running the script from a different folder than expected.
- Confusing npm's version with Node's version.
- Installing an end-of-life runtime for a new learning project.

## Key takeaways

- Verify both node and npm before starting.
- Run JavaScript files with node followed by the file name.
- Record the runtime version used by a project.

| Previous: [Chapter 002](./002-understand-nodejs.md) | [Course home](../README.md) | Next: [Chapter 004 - Understand JavaScript Requirements](./004-understand-javascript-requirements.md) |


## References

- [Download Node.js](https://nodejs.org/en/download)

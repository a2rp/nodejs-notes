# Chapter 037 - Manage Node.js Processes

| Previous: [Chapter 036 - Use Modern JavaScript Features](./036-use-modern-javascript-features.md) | [Course home](../README.md) | Next: [Chapter 038 - Add TypeScript to a Project](./038-add-typescript-to-a-project.md) |

**Section:** Runtime and tooling  
**Prerequisites:** Node.js basics and JavaScript functions  
**Core idea:** The process object exposes runtime arguments, environment variables, signals, streams, and exit status.

## How it works

Read configuration from environment variables instead of hard-coding deployment values. Set process.exitCode for a controlled failure; calling process.exit immediately can interrupt pending output or cleanup. Listen for termination signals when the program owns resources that need closing.

## Example

~~~json
console.log("Arguments:", process.argv.slice(2));
console.log("Mode:", process.env.NODE_ENV ?? "development");

function main() {
  if (!process.env.APP_MODE) {
    console.error("APP_MODE is required");
    process.exitCode = 1;
    return;
  }
  console.log("Application mode:", process.env.APP_MODE);
}
main();
~~~

Separate configuration from program logic. Keep commands repeatable and use one small example to confirm each new tool or feature before applying it to a complete application.

## A practical second step

Add a focused test or check around the behavior. Include a normal input, a missing or invalid input, and a failure path. Keep useful messages for developers while avoiding exposure of secrets or machine-specific information.

## Solved questions

1. **What is the purpose of this topic?** The process object exposes runtime arguments, environment variables, signals, streams, and exit status.
2. **What is one important limitation?** Static configuration or type declarations do not replace runtime validation of external values.
3. **How should a team adopt this tool?** Document its command, keep configuration shared, and run the same check locally and in CI.

## Exercises with solved answers

### Exercise 1

Read a PORT environment variable with a default and validate it.

**Solution:** Convert process.env.PORT ?? '3000' with Number and require an integer between 1 and 65535.

### Exercise 2

Name one check to run before committing.

**Solution:** Run the relevant project script and inspect the exit status. Fix errors rather than suppressing them without a reason.

## Coding challenge: Add the topic to a project

Create a script that accepts a filename argument and reports a useful usage message when it is missing.

**Solved solution:** Read process.argv.slice(2), check the required argument count, print usage to stderr and set exitCode to 1 when absent, otherwise continue.

## Common mistakes

- Assuming environment or type declarations prove external input is valid.
- Adding tooling without documenting how to run it.
- Ignoring failing checks or hiding errors.

## Key takeaways

- Keep setup repeatable and team-visible.
- Validate values at runtime boundaries.
- Use automated checks as feedback, not as a substitute for understanding.

| Previous: [Chapter 036 - Use Modern JavaScript Features](./036-use-modern-javascript-features.md) | [Course home](../README.md) | Next: [Chapter 038 - Add TypeScript to a Project](./038-add-typescript-to-a-project.md) |


## References

- [Child process API](https://nodejs.org/api/child_process.html)

# Chapter 018 - Create Useful npm Scripts

| Previous: [Chapter 017 - Understand package.json](./017-understand-package-json.md) | [Course home](../README.md) | Next: [Chapter 019 - Manage Project Dependencies](./019-manage-project-dependencies.md) |

**Section:** Project workflow  
**Prerequisites:** Node.js basics and terminal use  
**Core idea:** npm scripts give a project stable, memorable commands for common tasks.

## Why this matters

Scripts are commands stored in package.json. The pre and post naming conventions can run hooks around a script, but explicit scripts are easier for beginners to follow. Use npm run for custom names; start and test have shorter npm commands.

## Example: inspect and apply the idea

~~~json
{
  "scripts": {
    "start": "node src/server.js",
    "dev": "node --watch src/server.js",
    "test": "node --test",
    "check": "npm test"
  }
}
~~~

The example is a starting point. Adjust names and commands to match the project, then validate the file and run the relevant npm command.

## A second practical example

For a team project, keep configuration in one predictable place, document commands, and verify changes from a fresh checkout. Record only intentional dependencies and review what will be distributed.

## Solved questions

1. **What is the main purpose of this topic?** npm scripts give a project stable, memorable commands for common tasks.
2. **What should be checked before changing it?** Confirm the project behavior, run its existing checks, and review the resulting files.
3. **What is a safe workflow?** Make one focused change, validate it locally, and keep generated or secret data out of version control.

## Exercises with solved answers

### Exercise 1

Add a check script that runs tests and syntax checks.

**Solution:** Use a command such as node --check src/server.js && npm test on shells that support &&, or split validation into separate scripts.

### Exercise 2

Name one mistake a beginner should avoid in this area.

**Solution:** Avoid making an unreviewed change that silently alters the behavior of teammates or deployed environments. Validate the result and explain the choice.

## Coding challenge: Apply the topic in a small project

Design a repeatable workflow with start, dev, test, and lint commands.

**Solved solution:** Add four scripts with explicit commands. Install any linter as a development dependency and verify each command from a clean terminal.

## Common mistakes

- Treating generated project metadata as unimportant.
- Making a change without checking its effect on installation or runtime behavior.
- Storing credentials or machine-specific paths in shared project files.

## Key takeaways

- Keep project setup clear and reproducible.
- Validate changes with the commands the project documents.
- Prefer a small, reviewed dependency and release surface.

| Previous: [Chapter 017 - Understand package.json](./017-understand-package-json.md) | [Course home](../README.md) | Next: [Chapter 019 - Manage Project Dependencies](./019-manage-project-dependencies.md) |


## References

- [npm scripts](https://docs.npmjs.com/cli/using-npm/scripts)

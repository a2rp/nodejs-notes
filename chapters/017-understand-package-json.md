# Chapter 017 - Understand package.json

| Previous: [Chapter 016 - Work with npm](./016-work-with-npm.md) | [Course home](../README.md) | Next: [Chapter 018 - Create Useful npm Scripts](./018-create-useful-npm-scripts.md) |

**Section:** Project setup  
**Prerequisites:** Node.js basics and terminal use  
**Core idea:** package.json describes a projectâ€™s identity, module mode, scripts, and dependency ranges.

## Why this matters

Treat this file as project configuration that should be reviewed and kept valid JSON. A lockfile separately records the resolved dependency tree. The name should be lowercase and URL-safe; version should follow a deliberate release sequence.

## Example: inspect and apply the idea

~~~json
{
  "name": "study-api",
  "version": "1.0.0",
  "description": "A small learning project",
  "type": "module",
  "scripts": {
    "start": "node src/main.js",
    "test": "node --test"
  },
  "engines": {
    "node": ">=24"
  }
}
~~~

The example is a starting point. Adjust names and commands to match the project, then validate the file and run the relevant npm command.

## A second practical example

For a team project, keep configuration in one predictable place, document commands, and verify changes from a fresh checkout. Record only intentional dependencies and review what will be distributed.

## Solved questions

1. **What is the main purpose of this topic?** package.json describes a projectâ€™s identity, module mode, scripts, and dependency ranges.
2. **What should be checked before changing it?** Confirm the project behavior, run its existing checks, and review the resulting files.
3. **What is a safe workflow?** Make one focused change, validate it locally, and keep generated or secret data out of version control.

## Exercises with solved answers

### Exercise 1

Add a test script that uses Node's built-in test runner.

**Solution:** Add a scripts object containing test: node --test, then run npm test.

### Exercise 2

Name one mistake a beginner should avoid in this area.

**Solution:** Avoid making an unreviewed change that silently alters the behavior of teammates or deployed environments. Validate the result and explain the choice.

## Coding challenge: Apply the topic in a small project

Create a package manifest for a command-line greeting tool with a useful name, version, description, module type, and start command.

**Solved solution:** Use a valid JSON object with name greeting-tool, version 1.0.0, type module, and start mapped to node src/main.js. Confirm it parses by running npm run.

## Common mistakes

- Treating generated project metadata as unimportant.
- Making a change without checking its effect on installation or runtime behavior.
- Storing credentials or machine-specific paths in shared project files.

## Key takeaways

- Keep project setup clear and reproducible.
- Validate changes with the commands the project documents.
- Prefer a small, reviewed dependency and release surface.

| Previous: [Chapter 016 - Work with npm](./016-work-with-npm.md) | [Course home](../README.md) | Next: [Chapter 018 - Create Useful npm Scripts](./018-create-useful-npm-scripts.md) |


## References

- [package.json fields](https://docs.npmjs.com/cli/configuring-npm/package-json)

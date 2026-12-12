# Chapter 020 - Publish a Reusable Package

| Previous: [Chapter 019 - Manage Project Dependencies](./019-manage-project-dependencies.md) | [Course home](../README.md) | Next: [Chapter 021 - Build an HTTP Server](./021-build-an-http-server.md) |

**Section:** Project workflow  
**Prerequisites:** Node.js basics and terminal use  
**Core idea:** A package is reusable code with a documented public interface and release metadata.

## Why this matters

Before publishing, choose a unique package name, define the entry point and exported API, include a license, write usage instructions, and test the packed files. Use semantic versions: patch for compatible fixes, minor for compatible features, major for breaking changes. Never publish credentials.

## Example: inspect and apply the idea

~~~json
{
  "name": "tiny-greeting-kit",
  "version": "1.0.0",
  "description": "Small greeting helpers",
  "main": "index.js",
  "files": ["index.js", "README.md", "LICENSE"]
}
~~~

The example is a starting point. Adjust names and commands to match the project, then validate the file and run the relevant npm command.

## A second practical example

For a team project, keep configuration in one predictable place, document commands, and verify changes from a fresh checkout. Record only intentional dependencies and review what will be distributed.

## Solved questions

1. **What is the main purpose of this topic?** A package is reusable code with a documented public interface and release metadata.
2. **What should be checked before changing it?** Confirm the project behavior, run its existing checks, and review the resulting files.
3. **What is a safe workflow?** Make one focused change, validate it locally, and keep generated or secret data out of version control.

## Exercises with solved answers

### Exercise 1

Which version part changes for a backward-compatible feature?

**Solution:** The minor version, for example 1.2.0 to 1.3.0.

### Exercise 2

Name one mistake a beginner should avoid in this area.

**Solution:** Avoid making an unreviewed change that silently alters the behavior of teammates or deployed environments. Validate the result and explain the choice.

## Coding challenge: Apply the topic in a small project

Prepare a package checklist and inspect exactly which files would be included before publishing.

**Solved solution:** Run the package preview command, verify the file list, check README and license, run tests, and confirm no secrets or local configuration are included. Publish only after the package name and release contents are reviewed.

## Common mistakes

- Treating generated project metadata as unimportant.
- Making a change without checking its effect on installation or runtime behavior.
- Storing credentials or machine-specific paths in shared project files.

## Key takeaways

- Keep project setup clear and reproducible.
- Validate changes with the commands the project documents.
- Prefer a small, reviewed dependency and release surface.

| Previous: [Chapter 019 - Manage Project Dependencies](./019-manage-project-dependencies.md) | [Course home](../README.md) | Next: [Chapter 021 - Build an HTTP Server](./021-build-an-http-server.md) |


## References

- [Publishing packages](https://docs.npmjs.com/creating-and-publishing-unscoped-public-packages)

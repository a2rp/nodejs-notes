# Chapter 019 - Manage Project Dependencies

| Previous: [Chapter 018 - Create Useful npm Scripts](./018-create-useful-npm-scripts.md) | [Course home](../README.md) | Next: [Chapter 020 - Publish a Reusable Package](./020-publish-a-reusable-package.md) |

**Section:** Project workflow  
**Prerequisites:** Node.js basics and terminal use  
**Core idea:** Dependencies are external packages a project relies on; keep them minimal, reviewed, and reproducible.

## Why this matters

Runtime dependencies ship with the application. Development dependencies support authoring, testing, and building. A lockfile records exact resolutions. Review package age, permissions, update notes, and security reports before adopting a package.

## Example: inspect and apply the idea

~~~json
npm install express
npm install --save-dev eslint
npm ls --depth=0
npm uninstall eslint
npm audit
~~~

The example is a starting point. Adjust names and commands to match the project, then validate the file and run the relevant npm command.

## A second practical example

For a team project, keep configuration in one predictable place, document commands, and verify changes from a fresh checkout. Record only intentional dependencies and review what will be distributed.

## Solved questions

1. **What is the main purpose of this topic?** Dependencies are external packages a project relies on; keep them minimal, reviewed, and reproducible.
2. **What should be checked before changing it?** Confirm the project behavior, run its existing checks, and review the resulting files.
3. **What is a safe workflow?** Make one focused change, validate it locally, and keep generated or secret data out of version control.

## Exercises with solved answers

### Exercise 1

A formatter is only needed while developing. Where should it be recorded?

**Solution:** As a development dependency, installed with npm install --save-dev formatter-name.

### Exercise 2

Name one mistake a beginner should avoid in this area.

**Solution:** Avoid making an unreviewed change that silently alters the behavior of teammates or deployed environments. Validate the result and explain the choice.

## Coding challenge: Apply the topic in a small project

Audit a small project: identify direct dependencies, inspect why each is needed, and remove one unused package.

**Solved solution:** Use npm ls --depth=0, search the source for imports, uninstall only a package with no use, run tests, and commit the manifest and lockfile together.

## Common mistakes

- Treating generated project metadata as unimportant.
- Making a change without checking its effect on installation or runtime behavior.
- Storing credentials or machine-specific paths in shared project files.

## Key takeaways

- Keep project setup clear and reproducible.
- Validate changes with the commands the project documents.
- Prefer a small, reviewed dependency and release surface.

| Previous: [Chapter 018 - Create Useful npm Scripts](./018-create-useful-npm-scripts.md) | [Course home](../README.md) | Next: [Chapter 020 - Publish a Reusable Package](./020-publish-a-reusable-package.md) |


## References

- [Managing dependencies](https://docs.npmjs.com/cli/using-npm/dependency-types)

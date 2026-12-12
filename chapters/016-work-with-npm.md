# Chapter 016 - Work with npm

| Previous: [Chapter 015 - Use ECMAScript Modules](./015-use-ecmascript-modules.md) | [Course home](../README.md) | Next: [Chapter 017 - Understand package.json](./017-understand-package-json.md) |

**Section:** Project tools  
**Core idea:** npm installs packages and runs project scripts.

## Initialize and install

~~~sh
npm init -y
npm install express
npm install --save-dev eslint
~~~

The first command creates package.json. Runtime dependencies are needed by the application; development dependencies support authoring and testing.

## Inspect and maintain

~~~sh
npm list --depth=0
npm uninstall express
npm audit
~~~

Read audit details and verify proposed updates. Do not install packages from untrusted sources. Commit package metadata and the lockfile so teammates can reproduce the dependency tree.

## Add scripts

~~~json
{
  "scripts": {
    "start": "node src/server.js",
    "test": "node --test"
  }
}
~~~

Run npm start or npm test. Scripts establish repeatable project commands.

## Solved questions

1. **What does npm install do?** Installs and records a dependency.
2. **Why commit the lockfile?** It captures a resolved dependency tree.
3. **What belongs in devDependencies?** Tools used to develop, lint, or test the application.

## Exercises with solutions

### Exercise 1: Add a test command

**Solution:** Put test and its command inside the package.json scripts object.

### Exercise 2: Install a development tool

**Solution:** Run npm install --save-dev followed by the package name.

## Coding challenge: Minimal npm workflow

**Solved solution:** Initialize a project, add start and test scripts, install one runtime dependency, then inspect the top-level dependency list. Commit package.json and the lockfile.

## Common mistakes

- Removing the lockfile without a reason.
- Installing development-only tools as runtime dependencies.
- Running npm commands from the wrong project folder.

## Key takeaways

- npm manages dependencies and scripts.
- Keep package metadata and lockfile aligned.
- Review dependencies before adding or upgrading them.

| Previous: [Chapter 015 - Use ECMAScript Modules](./015-use-ecmascript-modules.md) | [Course home](../README.md) | Next: [Chapter 017 - Understand package.json](./017-understand-package-json.md) |


## References

- [npm documentation](https://docs.npmjs.com/)

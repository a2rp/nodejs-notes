# Chapter 081 - Automate Checks with CI/CD

| Previous: [Chapter 080 - Separate Development and Production](./080-separate-development-and-production.md) | [Course home](../README.md) | Next: [Chapter 082 - Secure a Node.js Application](./082-secure-a-nodejs-application.md) |

**Section:** Production readiness  
**Prerequisites:** Node.js application setup and automated tests  
**Core idea:** CI/CD automates repeatable checks and controlled delivery whenever code changes.

## How it works

A pipeline should install from the lockfile, run lint/type checks and tests, and build the deployable artifact. Protect secrets, grant workflows only required permissions, pin actions deliberately, and never execute untrusted pull-request code with production credentials.

## Example

~~~yaml
name: Node checks
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 24
          cache: npm
      - run: npm ci
      - run: npm test
~~~

Store configuration separately from source. Make failure visible early, limit the privileges of automation and application accounts, and test the release process before relying on it.

## A second practical pattern

Document which settings differ by environment and how changes are rolled back. Test both the successful path and the case where required configuration or a dependency is missing. Do not put credentials in example files committed to the repository.

## Solved questions

1. **What is the central goal?** CI/CD automates repeatable checks and controlled delivery whenever code changes.
2. **Where should secrets be stored?** In protected environment configuration or a managed secret store.
3. **What should be done before production release?** Run automated checks, validate configuration, review permissions, and prepare health checks and rollback steps.

## Exercises with solved answers

### Exercise 1

Why prefer npm ci in automated builds?

**Solution:** It installs exactly from the lockfile and fails when the manifest and lockfile disagree.

### Exercise 2

Name one risk to prevent.

**Solution:** Prevent secret leakage, overbroad permissions, unvalidated input, or a deployment without rollback and health checks.

## Coding challenge: Put the practice into a project

Design a CI workflow that runs lint, tests, and build.

**Solved solution:** Check out the code, set the intended Node version, install with npm ci, run npm run lint, npm test, and npm run build. Keep deploy credentials out of untrusted jobs.

## Common mistakes

- Committing secrets or printing them in logs.
- Treating development checks as a production security boundary.
- Giving automation or database users unnecessary permissions.
- Deploying without monitoring or rollback steps.

## Key takeaways

- Validate configuration and user input early.
- Apply least privilege and protect secrets.
- Automate checks while keeping deployment controlled.

| Previous: [Chapter 080 - Separate Development and Production](./080-separate-development-and-production.md) | [Course home](../README.md) | Next: [Chapter 082 - Secure a Node.js Application](./082-secure-a-nodejs-application.md) |


## References

- [GitHub Actions documentation](https://docs.github.com/en/actions)

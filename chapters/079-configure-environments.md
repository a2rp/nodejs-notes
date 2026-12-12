# Chapter 079 - Configure Environments

| Previous: [Chapter 078 - Test Browser Flows with Playwright](./078-test-browser-flows-with-playwright.md) | [Course home](../README.md) | Next: [Chapter 080 - Separate Development and Production](./080-separate-development-and-production.md) |

**Section:** Production readiness  
**Prerequisites:** Node.js application setup and automated tests  
**Core idea:** Environment configuration lets one application run safely with different settings in development, testing, and production.

## How it works

Validate required configuration once during startup so failures are immediate and clear. Keep secrets in a secret store or protected environment, never in source control. Use separate credentials and databases for tests and production.

## Example

~~~js
function required(name) {
  const value = process.env[name];
  if (!value) throw new Error("Missing required configuration: " + name);
  return value;
}

const config = {
  port: Number(process.env.PORT ?? 3000),
  databaseUrl: required("DATABASE_URL"),
  nodeEnv: process.env.NODE_ENV ?? "development"
};
~~~

Store configuration separately from source. Make failure visible early, limit the privileges of automation and application accounts, and test the release process before relying on it.

## A second practical pattern

Document which settings differ by environment and how changes are rolled back. Test both the successful path and the case where required configuration or a dependency is missing. Do not put credentials in example files committed to the repository.

## Solved questions

1. **What is the central goal?** Environment configuration lets one application run safely with different settings in development, testing, and production.
2. **Where should secrets be stored?** In protected environment configuration or a managed secret store.
3. **What should be done before production release?** Run automated checks, validate configuration, review permissions, and prepare health checks and rollback steps.

## Exercises with solved answers

### Exercise 1

What should the program do if a required database URL is missing?

**Solution:** Fail startup with a clear configuration error rather than running partially or waiting for the first request to fail.

### Exercise 2

Name one risk to prevent.

**Solution:** Prevent secret leakage, overbroad permissions, unvalidated input, or a deployment without rollback and health checks.

## Coding challenge: Put the practice into a project

Create a config loader that validates port and required service URL.

**Solved solution:** Parse the port, require an integer from 1 to 65535, require the service URL, and return a typed plain configuration object. Test missing and malformed values.

## Common mistakes

- Committing secrets or printing them in logs.
- Treating development checks as a production security boundary.
- Giving automation or database users unnecessary permissions.
- Deploying without monitoring or rollback steps.

## Key takeaways

- Validate configuration and user input early.
- Apply least privilege and protect secrets.
- Automate checks while keeping deployment controlled.

| Previous: [Chapter 078 - Test Browser Flows with Playwright](./078-test-browser-flows-with-playwright.md) | [Course home](../README.md) | Next: [Chapter 080 - Separate Development and Production](./080-separate-development-and-production.md) |


## References

- [Node.js environment variables](https://nodejs.org/api/environment_variables.html)

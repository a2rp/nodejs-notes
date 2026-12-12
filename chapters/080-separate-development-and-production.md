# Chapter 080 - Separate Development and Production

| Previous: [Chapter 079 - Configure Environments](./079-configure-environments.md) | [Course home](../README.md) | Next: [Chapter 081 - Automate Checks with CI/CD](./081-automate-checks-with-ci-cd.md) |

**Section:** Production readiness  
**Prerequisites:** Node.js application setup and automated tests  
**Core idea:** Development favors fast feedback; production needs controlled configuration, security, observability, and predictable operations.

## How it works

Do not assume files, hostnames, or credentials are the same in every environment. Disable verbose error details in production, use secure cookies over HTTPS, and test the production build before release. Avoid treating NODE_ENV alone as a security boundary.

## Example

~~~js
const isProduction = process.env.NODE_ENV === "production";

if (!isProduction) {
  console.log("Development diagnostics enabled");
}

const port = Number(process.env.PORT ?? 3000);
server.listen(port, "0.0.0.0");
~~~

Store configuration separately from source. Make failure visible early, limit the privileges of automation and application accounts, and test the release process before relying on it.

## A second practical pattern

Document which settings differ by environment and how changes are rolled back. Test both the successful path and the case where required configuration or a dependency is missing. Do not put credentials in example files committed to the repository.

## Solved questions

1. **What is the central goal?** Development favors fast feedback; production needs controlled configuration, security, observability, and predictable operations.
2. **Where should secrets be stored?** In protected environment configuration or a managed secret store.
3. **What should be done before production release?** Run automated checks, validate configuration, review permissions, and prepare health checks and rollback steps.

## Exercises with solved answers

### Exercise 1

Should production responses include stack traces?

**Solution:** No. Log them securely on the server and send a generic error response.

### Exercise 2

Name one risk to prevent.

**Solution:** Prevent secret leakage, overbroad permissions, unvalidated input, or a deployment without rollback and health checks.

## Coding challenge: Put the practice into a project

Prepare a checklist for promoting a release from test to production.

**Solved solution:** Run automated tests, build artifacts, validate configuration, migrate schema safely, confirm rollback plan and health checks, deploy gradually, and monitor error rate.

## Common mistakes

- Committing secrets or printing them in logs.
- Treating development checks as a production security boundary.
- Giving automation or database users unnecessary permissions.
- Deploying without monitoring or rollback steps.

## Key takeaways

- Validate configuration and user input early.
- Apply least privilege and protect secrets.
- Automate checks while keeping deployment controlled.

| Previous: [Chapter 079 - Configure Environments](./079-configure-environments.md) | [Course home](../README.md) | Next: [Chapter 081 - Automate Checks with CI/CD](./081-automate-checks-with-ci-cd.md) |


## References

- [Node.js production best practices](https://nodejs.org/en/learn/getting-started/security-best-practices)

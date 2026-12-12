# Chapter 082 - Secure a Node.js Application

| Previous: [Chapter 081 - Automate Checks with CI/CD](./081-automate-checks-with-ci-cd.md) | [Course home](../README.md) | Next: [Chapter 083 - Deploy a Modern Node.js App](./083-deploy-a-modern-nodejs-app.md) |

**Section:** Security  
**Prerequisites:** Node.js application setup and automated tests  
**Core idea:** Application security comes from validating inputs, limiting permissions, protecting secrets, and updating dependencies.

## How it works

Validate data at every trust boundary. Use parameterized database queries, output encoding, secure cookies, rate limits, least-privilege accounts, dependency review, and safe error responses. Keep secrets out of logs. Security also includes backups, patching, and incident response.

## Example

~~~js
function validateCreateTask(body) {
  if (!body || typeof body.title !== "string") {
    throw new TypeError("title must be text");
  }
  const title = body.title.trim();
  if (title.length < 1 || title.length > 160) {
    throw new RangeError("title length is invalid");
  }
  return { title };
}
~~~

Store configuration separately from source. Make failure visible early, limit the privileges of automation and application accounts, and test the release process before relying on it.

## A second practical pattern

Document which settings differ by environment and how changes are rolled back. Test both the successful path and the case where required configuration or a dependency is missing. Do not put credentials in example files committed to the repository.

## Solved questions

1. **What is the central goal?** Application security comes from validating inputs, limiting permissions, protecting secrets, and updating dependencies.
2. **Where should secrets be stored?** In protected environment configuration or a managed secret store.
3. **What should be done before production release?** Run automated checks, validate configuration, review permissions, and prepare health checks and rollback steps.

## Exercises with solved answers

### Exercise 1

Why is client-side validation insufficient?

**Solution:** A client can be bypassed or modified. The server must validate independently.

### Exercise 2

Name one risk to prevent.

**Solution:** Prevent secret leakage, overbroad permissions, unvalidated input, or a deployment without rollback and health checks.

## Coding challenge: Put the practice into a project

Create a security checklist for a JSON endpoint.

**Solved solution:** Require authentication where needed, authorize resource access, validate schema and size, parameterize queries, rate-limit abuse, use safe output handling, log without secrets, and test rejection cases.

## Common mistakes

- Committing secrets or printing them in logs.
- Treating development checks as a production security boundary.
- Giving automation or database users unnecessary permissions.
- Deploying without monitoring or rollback steps.

## Key takeaways

- Validate configuration and user input early.
- Apply least privilege and protect secrets.
- Automate checks while keeping deployment controlled.

| Previous: [Chapter 081 - Automate Checks with CI/CD](./081-automate-checks-with-ci-cd.md) | [Course home](../README.md) | Next: [Chapter 083 - Deploy a Modern Node.js App](./083-deploy-a-modern-nodejs-app.md) |


## References

- [OWASP Node.js Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Nodejs_Security_Cheat_Sheet.html)

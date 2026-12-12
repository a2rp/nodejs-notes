# Chapter 048 - Create a MySQL Database

| Previous: [Chapter 047 - Connect Node.js to MySQL](./047-connect-nodejs-to-mysql.md) | [Course home](../README.md) | Next: [Chapter 049 - Create a MySQL Table](./049-create-a-mysql-table.md) |

**Section:** Database applications  
**Prerequisites:** Express routes, HTTP, and asynchronous functions  
**Core idea:** A database groups related tables and provides a boundary for permissions, storage, and application data.

## How it works

Database creation is usually an administrative or migration task, not something every web request should attempt. Use a dedicated database account for setup, choose character encoding deliberately, and keep production changes reviewed and repeatable.

## Example: a focused pattern

~~~js
const mysql = require("mysql2/promise");

async function createDatabase() {
  const connection = await mysql.createConnection({
    host: process.env.DB_HOST,
    user: process.env.DB_ADMIN_USER,
    password: process.env.DB_ADMIN_PASSWORD
  });
  try {
    await connection.query("CREATE DATABASE IF NOT EXISTS task_app");
  } finally {
    await connection.end();
  }
}
~~~

Keep secrets on the server, bind user-provided values safely, and ensure every asynchronous failure reaches an error handler. Separate application setup from listening so routes can be tested.

## Another practical example

Add a route or helper that returns a predictable JSON shape and status. Test successful input, missing data, invalid input, and permission failure. Do not expose stack traces or credentials to the client.

## Solved questions

1. **What is the purpose of this chapter's topic?** A database groups related tables and provides a boundary for permissions, storage, and application data.
2. **What should never be trusted without checking?** Client-provided identity, identifiers, and data.
3. **Where should credentials live?** In protected server-side configuration, not browser code or source control.

## Exercises with solved answers

### Exercise 1

Should the public API create its database every time it starts?

**Solution:** Generally no. Use a controlled setup or migration step and a least-privilege application account.

### Exercise 2

Name one case to test beyond the happy path.

**Solution:** Test a missing record, rejected permission, malformed data, or unavailable dependency, then confirm safe status and response behavior.

## Coding challenge: Build a safe feature

Write a setup script that creates a database only when missing and always closes its connection.

**Solved solution:** Open an administrative connection from protected environment values, issue CREATE DATABASE IF NOT EXISTS with a trusted fixed identifier, and close the connection in finally.

## Common mistakes

- Sending secrets to browser code.
- Concatenating client values into SQL.
- Confusing authentication with authorization.
- Failing to close connections or handle promise rejections.

## Key takeaways

- Validate and authorize on the server.
- Parameterize database values and restrict credentials.
- Keep route behavior testable and errors safe.

| Previous: [Chapter 047 - Connect Node.js to MySQL](./047-connect-nodejs-to-mysql.md) | [Course home](../README.md) | Next: [Chapter 049 - Create a MySQL Table](./049-create-a-mysql-table.md) |


## References

- [MySQL CREATE DATABASE](https://dev.mysql.com/doc/refman/8.4/en/create-database.html)

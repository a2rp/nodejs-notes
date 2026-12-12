# Chapter 047 - Connect Node.js to MySQL

| Previous: [Chapter 046 - Connect a Frontend to Node.js](./046-connect-a-frontend-to-nodejs.md) | [Course home](../README.md) | Next: [Chapter 048 - Create a MySQL Database](./048-create-a-mysql-database.md) |

**Section:** Database applications  
**Prerequisites:** Express routes, HTTP, and asynchronous functions  
**Core idea:** A database driver lets Node.js execute parameterized SQL and map database rows into application data.

## How it works

Use a connection pool for concurrent application requests and parameter placeholders for values. Keep credentials in environment configuration, grant the app only required database privileges, and close the pool during graceful shutdown. Do not concatenate user input into SQL.

## Example: a focused pattern

~~~js
import mysql from "mysql2/promise";

const pool = mysql.createPool({
  host: process.env.DB_HOST,
  user: process.env.DB_USER,
  password: process.env.DB_PASSWORD,
  database: process.env.DB_NAME,
  connectionLimit: 10
});

const [rows] = await pool.execute(
  "SELECT id, title FROM tasks WHERE owner_id = ?",
  [42]
);
~~~

Keep secrets on the server, bind user-provided values safely, and ensure every asynchronous failure reaches an error handler. Separate application setup from listening so routes can be tested.

## Another practical example

Add a route or helper that returns a predictable JSON shape and status. Test successful input, missing data, invalid input, and permission failure. Do not expose stack traces or credentials to the client.

## Solved questions

1. **What is the purpose of this chapter's topic?** A database driver lets Node.js execute parameterized SQL and map database rows into application data.
2. **What should never be trusted without checking?** Client-provided identity, identifiers, and data.
3. **Where should credentials live?** In protected server-side configuration, not browser code or source control.

## Exercises with solved answers

### Exercise 1

Why use a placeholder for owner_id?

**Solution:** The driver safely binds the value separately from SQL syntax, reducing injection risk and handling value encoding.

### Exercise 2

Name one case to test beyond the happy path.

**Solution:** Test a missing record, rejected permission, malformed data, or unavailable dependency, then confirm safe status and response behavior.

## Coding challenge: Build a safe feature

Write a function that lists a user's tasks using a pool.

**Solved solution:** Use pool.execute with a query containing a ? placeholder and [userId], return rows, and let database errors propagate to a centralized handler.

## Common mistakes

- Sending secrets to browser code.
- Concatenating client values into SQL.
- Confusing authentication with authorization.
- Failing to close connections or handle promise rejections.

## Key takeaways

- Validate and authorize on the server.
- Parameterize database values and restrict credentials.
- Keep route behavior testable and errors safe.

| Previous: [Chapter 046 - Connect a Frontend to Node.js](./046-connect-a-frontend-to-nodejs.md) | [Course home](../README.md) | Next: [Chapter 048 - Create a MySQL Database](./048-create-a-mysql-database.md) |


## References

- [mysql2 documentation](https://sidorares.github.io/node-mysql2/docs)

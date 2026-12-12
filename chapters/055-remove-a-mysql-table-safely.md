# Chapter 055 - Remove a MySQL Table Safely

| Previous: [Chapter 054 - Delete MySQL Rows](./054-delete-mysql-rows.md) | [Course home](../README.md) | Next: [Chapter 056 - Update MySQL Rows](./056-update-mysql-rows.md) |

**Section:** MySQL schema operations  
**Prerequisites:** Parameterized SQL and database connection pools  
**Core idea:** DROP TABLE removes an entire table definition and its data, so it belongs in a deliberate schema change.

## How it works

Dropping a table is destructive. Use reviewed migrations, backups, least-privilege database accounts, and explicit environment checks. Do not expose table-dropping operations through a public request handler. Prefer a disposable local database for practice.

## Example: database operation

~~~js
// Run only in a reviewed migration or disposable test database:
await connection.query("DROP TABLE IF EXISTS temporary_import");
~~~

Use a stable connection pool and bind user values separately from query syntax. For any write operation, consider authorization, input validation, affected-row behavior, and whether a transaction is required.

## Another practical example

Put the query inside a repository function with a clear input and return value. Test the normal case, no matching row, invalid input, and database failure. Keep destructive schema operations in reviewed migrations rather than request handlers.

## Solved questions

1. **What does this SQL operation change?** DROP TABLE removes an entire table definition and its data, so it belongs in a deliberate schema change.
2. **What is the biggest safety concern?** An overly broad or unauthorized condition can change unintended records.
3. **How should values be supplied?** Through parameter placeholders and a values array.

## Exercises with solved answers

### Exercise 1

What is the difference between DELETE and DROP TABLE?

**Solution:** DELETE removes selected rows while retaining the table; DROP TABLE removes the table structure and all its rows.

### Exercise 2

Name one safeguard for a write.

**Solution:** Use a precise bound WHERE clause, validate and authorize the target, and check the result count.

## Coding challenge: Add a safe repository method

Write a safe migration checklist before removing a deprecated table.

**Solved solution:** Confirm the target environment, inventory dependencies, back up data, deploy code that no longer depends on the table, review the migration, test restoration, and run it with controlled privileges.

## Common mistakes

- Omitting or weakening the WHERE clause.
- Concatenating client data into SQL.
- Performing destructive schema work from an ordinary API route.
- Ignoring affected-row results.

## Key takeaways

- Bind every user-controlled value.
- Make write conditions precise and authorized.
- Treat schema destruction as a reviewed migration.

| Previous: [Chapter 054 - Delete MySQL Rows](./054-delete-mysql-rows.md) | [Course home](../README.md) | Next: [Chapter 056 - Update MySQL Rows](./056-update-mysql-rows.md) |


## References

- [MySQL DROP TABLE](https://dev.mysql.com/doc/refman/8.4/en/drop-table.html)

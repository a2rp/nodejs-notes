# Chapter 054 - Delete MySQL Rows

| Previous: [Chapter 053 - Sort MySQL Rows](./053-sort-mysql-rows.md) | [Course home](../README.md) | Next: [Chapter 055 - Remove a MySQL Table Safely](./055-remove-a-mysql-table-safely.md) |

**Section:** MySQL CRUD  
**Prerequisites:** Parameterized SQL and database connection pools  
**Core idea:** DELETE removes rows; a missing or incorrect WHERE clause can affect far more data than intended.

## How it works

Authorize the owner before deletion and bind every identifier. For critical data, consider soft deletion, transaction boundaries, backups, and audit requirements. Confirm the affected row count and never build DELETE SQL directly from client text.

## Example: database operation

~~~js
const [result] = await pool.execute(
  "DELETE FROM tasks WHERE id = ? AND owner_id = ?",
  [taskId, userId]
);
console.log("Deleted rows:", result.affectedRows);
~~~

Use a stable connection pool and bind user values separately from query syntax. For any write operation, consider authorization, input validation, affected-row behavior, and whether a transaction is required.

## Another practical example

Put the query inside a repository function with a clear input and return value. Test the normal case, no matching row, invalid input, and database failure. Keep destructive schema operations in reviewed migrations rather than request handlers.

## Solved questions

1. **What does this SQL operation change?** DELETE removes rows; a missing or incorrect WHERE clause can affect far more data than intended.
2. **What is the biggest safety concern?** An overly broad or unauthorized condition can change unintended records.
3. **How should values be supplied?** Through parameter placeholders and a values array.

## Exercises with solved answers

### Exercise 1

Why include owner_id in the delete condition?

**Solution:** It restricts deletion to a row owned by the authenticated user and prevents an identifier alone from granting access.

### Exercise 2

Name one safeguard for a write.

**Solution:** Use a precise bound WHERE clause, validate and authorize the target, and check the result count.

## Coding challenge: Add a safe repository method

Implement a delete function that reports whether a task existed.

**Solved solution:** Execute a parameterized DELETE constrained by task id and owner id, then return result.affectedRows === 1. Do not disclose other users' records.

## Common mistakes

- Omitting or weakening the WHERE clause.
- Concatenating client data into SQL.
- Performing destructive schema work from an ordinary API route.
- Ignoring affected-row results.

## Key takeaways

- Bind every user-controlled value.
- Make write conditions precise and authorized.
- Treat schema destruction as a reviewed migration.

| Previous: [Chapter 053 - Sort MySQL Rows](./053-sort-mysql-rows.md) | [Course home](../README.md) | Next: [Chapter 055 - Remove a MySQL Table Safely](./055-remove-a-mysql-table-safely.md) |


## References

- [MySQL DELETE statement](https://dev.mysql.com/doc/refman/8.4/en/delete.html)

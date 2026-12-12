# Chapter 056 - Update MySQL Rows

| Previous: [Chapter 055 - Remove a MySQL Table Safely](./055-remove-a-mysql-table-safely.md) | [Course home](../README.md) | Next: [Chapter 057 - Limit MySQL Results](./057-limit-mysql-results.md) |

**Section:** MySQL CRUD  
**Prerequisites:** Parameterized SQL and database connection pools  
**Core idea:** UPDATE changes existing rows and should use a precise WHERE condition and bound values.

## How it works

Validate all new values and authorize the target before writing. Keep the WHERE clause narrow. Some drivers report changed rows differently from matched rows; understand the chosen driver's result semantics. Use a transaction when related updates must stay consistent.

## Example: database operation

~~~js
const [result] = await pool.execute(
  "UPDATE tasks SET title = ?, done = ? WHERE id = ? AND owner_id = ?",
  [newTitle, true, taskId, userId]
);
console.log("Changed rows:", result.affectedRows);
~~~

Use a stable connection pool and bind user values separately from query syntax. For any write operation, consider authorization, input validation, affected-row behavior, and whether a transaction is required.

## Another practical example

Put the query inside a repository function with a clear input and return value. Test the normal case, no matching row, invalid input, and database failure. Keep destructive schema operations in reviewed migrations rather than request handlers.

## Solved questions

1. **What does this SQL operation change?** UPDATE changes existing rows and should use a precise WHERE condition and bound values.
2. **What is the biggest safety concern?** An overly broad or unauthorized condition can change unintended records.
3. **How should values be supplied?** Through parameter placeholders and a values array.

## Exercises with solved answers

### Exercise 1

How do you prevent updating every row?

**Solution:** Include a precise WHERE condition, bind the target identifier, and verify the expected affected-row count.

### Exercise 2

Name one safeguard for a write.

**Solution:** Use a precise bound WHERE clause, validate and authorize the target, and check the result count.

## Coding challenge: Add a safe repository method

Write an update function that changes a task title only for its owner.

**Solved solution:** Validate the title, execute UPDATE with placeholders for title, id, and owner id, then return whether the expected row was changed. Handle zero matches as not found or not authorized according to policy.

## Common mistakes

- Omitting or weakening the WHERE clause.
- Concatenating client data into SQL.
- Performing destructive schema work from an ordinary API route.
- Ignoring affected-row results.

## Key takeaways

- Bind every user-controlled value.
- Make write conditions precise and authorized.
- Treat schema destruction as a reviewed migration.

| Previous: [Chapter 055 - Remove a MySQL Table Safely](./055-remove-a-mysql-table-safely.md) | [Course home](../README.md) | Next: [Chapter 057 - Limit MySQL Results](./057-limit-mysql-results.md) |


## References

- [MySQL UPDATE statement](https://dev.mysql.com/doc/refman/8.4/en/update.html)

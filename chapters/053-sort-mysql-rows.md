# Chapter 053 - Sort MySQL Rows

| Previous: [Chapter 052 - Filter MySQL Rows](./052-filter-mysql-rows.md) | [Course home](../README.md) | Next: [Chapter 054 - Delete MySQL Rows](./054-delete-mysql-rows.md) |

**Section:** MySQL CRUD  
**Prerequisites:** Parameterized SQL and database connection pools  
**Core idea:** ORDER BY controls result ordering and can combine multiple columns with ascending or descending direction.

## How it works

A database does not promise a useful row order unless ORDER BY is specified. Use a stable tie-breaker for pagination. Never insert a client-provided column name directly into SQL; map permitted choices to fixed SQL fragments.

## Example: database operation

~~~js
const [rows] = await pool.execute(
  "SELECT id, title, created_at FROM tasks WHERE owner_id = ? ORDER BY created_at DESC, id DESC",
  [42]
);
~~~

Use a stable connection pool and bind user values separately from query syntax. For any write operation, consider authorization, input validation, affected-row behavior, and whether a transaction is required.

## Another practical example

Put the query inside a repository function with a clear input and return value. Test the normal case, no matching row, invalid input, and database failure. Keep destructive schema operations in reviewed migrations rather than request handlers.

## Solved questions

1. **What does this SQL operation change?** ORDER BY controls result ordering and can combine multiple columns with ascending or descending direction.
2. **What is the biggest safety concern?** An overly broad or unauthorized condition can change unintended records.
3. **How should values be supplied?** Through parameter placeholders and a values array.

## Exercises with solved answers

### Exercise 1

Sort tasks newest first, then id newest first for ties.

**Solution:** Use ORDER BY created_at DESC, id DESC.

### Exercise 2

Name one safeguard for a write.

**Solution:** Use a precise bound WHERE clause, validate and authorize the target, and check the result count.

## Coding challenge: Add a safe repository method

Allow sorting tasks by title or date from a query parameter.

**Solved solution:** Create an allowlist mapping values such as title and date to fixed SQL identifiers, choose a safe default, and bind all data values as parameters.

## Common mistakes

- Omitting or weakening the WHERE clause.
- Concatenating client data into SQL.
- Performing destructive schema work from an ordinary API route.
- Ignoring affected-row results.

## Key takeaways

- Bind every user-controlled value.
- Make write conditions precise and authorized.
- Treat schema destruction as a reviewed migration.

| Previous: [Chapter 052 - Filter MySQL Rows](./052-filter-mysql-rows.md) | [Course home](../README.md) | Next: [Chapter 054 - Delete MySQL Rows](./054-delete-mysql-rows.md) |


## References

- [MySQL ORDER BY](https://dev.mysql.com/doc/refman/8.4/en/order-by-optimization.html)

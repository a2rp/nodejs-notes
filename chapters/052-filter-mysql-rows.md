# Chapter 052 - Filter MySQL Rows

| Previous: [Chapter 051 - Read Rows from MySQL](./051-read-rows-from-mysql.md) | [Course home](../README.md) | Next: [Chapter 053 - Sort MySQL Rows](./053-sort-mysql-rows.md) |

**Section:** MySQL CRUD  
**Prerequisites:** Database connection pool and basic SQL  
**Core idea:** WHERE limits query results to rows matching a condition.

## How it works

Use placeholders for values and combine conditions with AND or OR intentionally. SQL identifiers such as column names generally cannot be bound as value placeholders; allowlist dynamic sort choices rather than concatenating arbitrary client text.

## Example: parameterized database operation

~~~js
const [rows] = await pool.execute(
  "SELECT id, title FROM tasks WHERE owner_id = ? AND done = ?",
  [42, false]
);
~~~

Use a pool created once for the application. Bind values using the driverâ€™s placeholders, handle database errors centrally, and close the pool during graceful shutdown.

## A second practical pattern

Keep SQL in a repository or data-access function rather than mixing it with response formatting. Test the expected result, empty result, invalid input, and database failure. Use transactions when several writes form one logical operation.

## Solved questions

1. **What does this query operation do?** WHERE limits query results to rows matching a condition.
2. **Why should values be bound as parameters?** They stay separate from SQL syntax, which prevents values from changing the query structure.
3. **What is one scaling concern?** Unbounded reads can consume memory and database resources; use a limit or pagination.

## Exercises with solved answers

### Exercise 1

Find unfinished tasks for a particular owner.

**Solution:** Use WHERE owner_id = ? AND done = ? with the owner id and false as bound values.

### Exercise 2

Name one database constraint or query safeguard to consider.

**Solution:** Use appropriate NOT NULL, key, or foreign-key constraints, and bind user values rather than composing SQL from input.

## Coding challenge: Add a data-access function

Add an optional search term safely to a task-list query.

**Solved solution:** Build from a fixed set of SQL fragments and append only the known title predicate when needed; bind the search value separately. Do not concatenate raw user input into SQL.

## Common mistakes

- Using SELECT * when only a few columns are needed.
- Concatenating user input into a SQL statement.
- Returning every row without a limit.
- Forgetting to handle empty results and database errors.

## Key takeaways

- Keep schema and application assumptions aligned.
- Parameterize values and select only required data.
- Bound result size and make ordering explicit.

| Previous: [Chapter 051 - Read Rows from MySQL](./051-read-rows-from-mysql.md) | [Course home](../README.md) | Next: [Chapter 053 - Sort MySQL Rows](./053-sort-mysql-rows.md) |


## References

- [MySQL WHERE clause](https://dev.mysql.com/doc/refman/8.4/en/where-optimizations.html)

# Chapter 051 - Read Rows from MySQL

| Previous: [Chapter 050 - Insert Rows into MySQL](./050-insert-rows-into-mysql.md) | [Course home](../README.md) | Next: [Chapter 052 - Filter MySQL Rows](./052-filter-mysql-rows.md) |

**Section:** MySQL CRUD  
**Prerequisites:** Database connection pool and basic SQL  
**Core idea:** SELECT reads chosen columns from rows and returns result records to the application.

## How it works

Select only columns the caller needs. Add ordering when output order matters. Use pagination or limits for growing tables. Convert database results into a stable API shape instead of returning internal columns blindly.

## Example: parameterized database operation

~~~js
const [rows] = await pool.execute(
  "SELECT id, title, done FROM tasks ORDER BY id DESC LIMIT ?",
  [20]
);

for (const task of rows) {
  console.log(task.id, task.title, task.done);
}
~~~

Use a pool created once for the application. Bind values using the driverâ€™s placeholders, handle database errors centrally, and close the pool during graceful shutdown.

## A second practical pattern

Keep SQL in a repository or data-access function rather than mixing it with response formatting. Test the expected result, empty result, invalid input, and database failure. Use transactions when several writes form one logical operation.

## Solved questions

1. **What does this query operation do?** SELECT reads chosen columns from rows and returns result records to the application.
2. **Why should values be bound as parameters?** They stay separate from SQL syntax, which prevents values from changing the query structure.
3. **What is one scaling concern?** Unbounded reads can consume memory and database resources; use a limit or pagination.

## Exercises with solved answers

### Exercise 1

Read the id and title columns for the latest ten tasks.

**Solution:** Use SELECT id, title FROM tasks ORDER BY created_at DESC LIMIT ? with [10].

### Exercise 2

Name one database constraint or query safeguard to consider.

**Solution:** Use appropriate NOT NULL, key, or foreign-key constraints, and bind user values rather than composing SQL from input.

## Coding challenge: Add a data-access function

Build a repository function that returns a user's tasks.

**Solved solution:** Use a parameterized owner_id filter, select only required columns, order by created_at, set a limit, and return rows.

## Common mistakes

- Using SELECT * when only a few columns are needed.
- Concatenating user input into a SQL statement.
- Returning every row without a limit.
- Forgetting to handle empty results and database errors.

## Key takeaways

- Keep schema and application assumptions aligned.
- Parameterize values and select only required data.
- Bound result size and make ordering explicit.

| Previous: [Chapter 050 - Insert Rows into MySQL](./050-insert-rows-into-mysql.md) | [Course home](../README.md) | Next: [Chapter 052 - Filter MySQL Rows](./052-filter-mysql-rows.md) |


## References

- [MySQL SELECT statement](https://dev.mysql.com/doc/refman/8.4/en/select.html)

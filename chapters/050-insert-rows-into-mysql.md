# Chapter 050 - Insert Rows into MySQL

| Previous: [Chapter 049 - Create a MySQL Table](./049-create-a-mysql-table.md) | [Course home](../README.md) | Next: [Chapter 051 - Read Rows from MySQL](./051-read-rows-from-mysql.md) |

**Section:** MySQL CRUD  
**Prerequisites:** Database connection pool and basic SQL  
**Core idea:** INSERT adds rows; placeholders keep values separate from SQL syntax.

## How it works

List columns explicitly instead of relying on table order. Bind every external value through placeholders. For multiple rows, use a transaction when the group must succeed or fail together. Validate values before sending them to the database.

## Example: parameterized database operation

~~~js
const [result] = await pool.execute(
  "INSERT INTO tasks (owner_id, title) VALUES (?, ?)",
  [42, "Review notes"]
);
console.log(result.insertId);
~~~

Use a pool created once for the application. Bind values using the driverâ€™s placeholders, handle database errors centrally, and close the pool during graceful shutdown.

## A second practical pattern

Keep SQL in a repository or data-access function rather than mixing it with response formatting. Test the expected result, empty result, invalid input, and database failure. Use transactions when several writes form one logical operation.

## Solved questions

1. **What does this query operation do?** INSERT adds rows; placeholders keep values separate from SQL syntax.
2. **Why should values be bound as parameters?** They stay separate from SQL syntax, which prevents values from changing the query structure.
3. **What is one scaling concern?** Unbounded reads can consume memory and database resources; use a limit or pagination.

## Exercises with solved answers

### Exercise 1

Insert a title and owner id with a parameterized query.

**Solution:** Use INSERT INTO tasks (owner_id, title) VALUES (?, ?) and pass [ownerId, title] as values.

### Exercise 2

Name one database constraint or query safeguard to consider.

**Solution:** Use appropriate NOT NULL, key, or foreign-key constraints, and bind user values rather than composing SQL from input.

## Coding challenge: Add a data-access function

Create a function that inserts a task and returns its new id.

**Solved solution:** Call pool.execute with a fixed SQL statement and a values array. Return result.insertId; validate the title and owner id before executing.

## Common mistakes

- Using SELECT * when only a few columns are needed.
- Concatenating user input into a SQL statement.
- Returning every row without a limit.
- Forgetting to handle empty results and database errors.

## Key takeaways

- Keep schema and application assumptions aligned.
- Parameterize values and select only required data.
- Bound result size and make ordering explicit.

| Previous: [Chapter 049 - Create a MySQL Table](./049-create-a-mysql-table.md) | [Course home](../README.md) | Next: [Chapter 051 - Read Rows from MySQL](./051-read-rows-from-mysql.md) |


## References

- [MySQL INSERT statement](https://dev.mysql.com/doc/refman/8.4/en/insert.html)

# Chapter 049 - Create a MySQL Table

| Previous: [Chapter 048 - Create a MySQL Database](./048-create-a-mysql-database.md) | [Course home](../README.md) | Next: [Chapter 050 - Insert Rows into MySQL](./050-insert-rows-into-mysql.md) |

**Section:** MySQL CRUD  
**Prerequisites:** Database connection pool and basic SQL  
**Core idea:** A table defines a row structure with columns, data types, and constraints.

## How it works

Choose a primary key, bounded string sizes, nullability, defaults, and indexes based on access patterns. Keep schema changes in migration scripts so development and deployment use the same structure. Application accounts should not have schema modification privileges unless needed.

## Example: parameterized database operation

~~~js
await pool.execute(`
  CREATE TABLE IF NOT EXISTS tasks (
    id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY,
    owner_id BIGINT UNSIGNED NOT NULL,
    title VARCHAR(160) NOT NULL,
    done BOOLEAN NOT NULL DEFAULT FALSE,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
  )
`);
~~~

Use a pool created once for the application. Bind values using the driverâ€™s placeholders, handle database errors centrally, and close the pool during graceful shutdown.

## A second practical pattern

Keep SQL in a repository or data-access function rather than mixing it with response formatting. Test the expected result, empty result, invalid input, and database failure. Use transactions when several writes form one logical operation.

## Solved questions

1. **What does this query operation do?** A table defines a row structure with columns, data types, and constraints.
2. **Why should values be bound as parameters?** They stay separate from SQL syntax, which prevents values from changing the query structure.
3. **What is one scaling concern?** Unbounded reads can consume memory and database resources; use a limit or pagination.

## Exercises with solved answers

### Exercise 1

Why make title NOT NULL?

**Solution:** The application requires a title for every task, so the database enforces the same invariant.

### Exercise 2

Name one database constraint or query safeguard to consider.

**Solution:** Use appropriate NOT NULL, key, or foreign-key constraints, and bind user values rather than composing SQL from input.

## Coding challenge: Add a data-access function

Design a projects table with id, name, owner, and created timestamp.

**Solved solution:** Use a primary key, non-null name and owner id, suitable string length, timestamp default, and foreign key to the owner table where appropriate.

## Common mistakes

- Using SELECT * when only a few columns are needed.
- Concatenating user input into a SQL statement.
- Returning every row without a limit.
- Forgetting to handle empty results and database errors.

## Key takeaways

- Keep schema and application assumptions aligned.
- Parameterize values and select only required data.
- Bound result size and make ordering explicit.

| Previous: [Chapter 048 - Create a MySQL Database](./048-create-a-mysql-database.md) | [Course home](../README.md) | Next: [Chapter 050 - Insert Rows into MySQL](./050-insert-rows-into-mysql.md) |


## References

- [MySQL CREATE TABLE](https://dev.mysql.com/doc/refman/8.4/en/create-table.html)

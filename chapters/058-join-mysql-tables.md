# Chapter 058 - Join MySQL Tables

| Previous: [Chapter 057 - Limit MySQL Results](./057-limit-mysql-results.md) | [Course home](../README.md) | Next: [Chapter 059 - Connect Node.js to MongoDB](./059-connect-nodejs-to-mongodb.md) |

**Section:** MySQL CRUD  
**Prerequisites:** SELECT, filtering, and parameterized queries  
**Core idea:** A JOIN combines related rows from tables using a relationship such as a foreign key.

## How it works

Use explicit join conditions and qualify columns that appear in multiple tables. INNER JOIN returns matches; LEFT JOIN preserves every row from the left side even if related data is absent. Index join keys and select only columns required by the caller.

## Example: query with a bounded result

~~~js
const [rows] = await pool.execute(
  `SELECT tasks.id, tasks.title, users.name AS owner
   FROM tasks
   INNER JOIN users ON users.id = tasks.owner_id
   WHERE users.id = ?`,
  [ownerId]
);
~~~

Keep SQL identifiers fixed or chosen through an allowlist. Bind values with the driver, validate request parameters, and return a predictable response shape.

## A second practical pattern

Place this query in a data-access function, then test empty results, boundary page values, and relationships with no match. Use indexes on frequently filtered and joined columns after measuring query behavior.

## Solved questions

1. **What is the main idea?** A JOIN combines related rows from tables using a relationship such as a foreign key.
2. **Why specify order for paginated queries?** So page boundaries are repeatable rather than depending on unspecified row order.
3. **What should be checked before accepting page size?** Require a positive integer and enforce an upper bound.

## Exercises with solved answers

### Exercise 1

Which join keeps every task even if its user row is missing?

**Solution:** A LEFT JOIN with tasks on the left side.

### Exercise 2

Name one test for this query.

**Solution:** Test a boundary value and a case where no matching rows exist. For joins, include records with and without a related row.

## Coding challenge: Add a safe list query

List each project with its owner name, including projects whose owner is missing.

**Solved solution:** LEFT JOIN projects to users on owner id, select project columns and user name, and handle a null owner name in the output.

## Common mistakes

- Forgetting stable ordering when paginating.
- Allowing unbounded page sizes.
- Joining on the wrong key or using ambiguous column names.
- Returning fields the client does not need.

## Key takeaways

- Limit and order results intentionally.
- Use explicit join relationships and qualified columns.
- Validate pagination and keep query values parameterized.

| Previous: [Chapter 057 - Limit MySQL Results](./057-limit-mysql-results.md) | [Course home](../README.md) | Next: [Chapter 059 - Connect Node.js to MongoDB](./059-connect-nodejs-to-mongodb.md) |


## References

- [MySQL JOIN syntax](https://dev.mysql.com/doc/refman/8.4/en/join.html)

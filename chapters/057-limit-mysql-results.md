# Chapter 057 - Limit MySQL Results

| Previous: [Chapter 056 - Update MySQL Rows](./056-update-mysql-rows.md) | [Course home](../README.md) | Next: [Chapter 058 - Join MySQL Tables](./058-join-mysql-tables.md) |

**Section:** MySQL CRUD  
**Prerequisites:** SELECT, filtering, and parameterized queries  
**Core idea:** LIMIT caps result size; offset-based pagination can skip rows but should use stable ordering.

## How it works

Validate page and page size and cap page size to avoid expensive requests. Stable ordering prevents records from shifting arbitrarily between pages. For very large or rapidly changing tables, cursor pagination can be more efficient and consistent than a large offset.

## Example: query with a bounded result

~~~js
const page = 2;
const pageSize = 20;
const offset = (page - 1) * pageSize;

const [rows] = await pool.execute(
  "SELECT id, title FROM tasks ORDER BY id LIMIT ? OFFSET ?",
  [pageSize, offset]
);
~~~

Keep SQL identifiers fixed or chosen through an allowlist. Bind values with the driver, validate request parameters, and return a predictable response shape.

## A second practical pattern

Place this query in a data-access function, then test empty results, boundary page values, and relationships with no match. Use indexes on frequently filtered and joined columns after measuring query behavior.

## Solved questions

1. **What is the main idea?** LIMIT caps result size; offset-based pagination can skip rows but should use stable ordering.
2. **Why specify order for paginated queries?** So page boundaries are repeatable rather than depending on unspecified row order.
3. **What should be checked before accepting page size?** Require a positive integer and enforce an upper bound.

## Exercises with solved answers

### Exercise 1

Calculate the offset for page 3 with 10 items per page.

**Solution:** (3 - 1) * 10 = 20.

### Exercise 2

Name one test for this query.

**Solution:** Test a boundary value and a case where no matching rows exist. For joins, include records with and without a related row.

## Coding challenge: Add a safe list query

Implement a task-list query with a maximum page size of 50.

**Solved solution:** Parse page and requested size as positive integers, clamp size to 50, calculate the offset, bind both values, and order by a stable unique key.

## Common mistakes

- Forgetting stable ordering when paginating.
- Allowing unbounded page sizes.
- Joining on the wrong key or using ambiguous column names.
- Returning fields the client does not need.

## Key takeaways

- Limit and order results intentionally.
- Use explicit join relationships and qualified columns.
- Validate pagination and keep query values parameterized.

| Previous: [Chapter 056 - Update MySQL Rows](./056-update-mysql-rows.md) | [Course home](../README.md) | Next: [Chapter 058 - Join MySQL Tables](./058-join-mysql-tables.md) |


## References

- [MySQL LIMIT clause](https://dev.mysql.com/doc/refman/8.4/en/select.html)

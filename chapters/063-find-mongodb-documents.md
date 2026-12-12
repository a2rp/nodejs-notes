# Chapter 063 - Find MongoDB Documents

| Previous: [Chapter 062 - Insert MongoDB Documents](./062-insert-mongodb-documents.md) | [Course home](../README.md) | Next: [Chapter 064 - Query MongoDB Documents](./064-query-mongodb-documents.md) |

**Section:** MongoDB CRUD  
**Prerequisites:** MongoDB connection and collection basics  
**Core idea:** find and findOne retrieve documents matching a filter.

## How it works

An empty filter can match an entire collection, so always consider scope and result size. Use projection to return only needed fields, sorting for stable order, and limits for bounded responses. Use findOne when one document is expected.

## Example: a bounded query

~~~js
const cursor = tasks.find(
  { ownerId: 42, done: false },
  { projection: { title: 1, createdAt: 1 } }
).sort({ createdAt: -1 }).limit(25);

const rows = await cursor.toArray();
console.log(rows);
~~~

Keep filters explicit, validate every value, and limit results. Use repository functions to keep query details out of route handlers and to make tests straightforward.

## A second practical pattern

Test records that match, records that do not match, duplicate sort values, and invalid filter input. Add an index only when it supports a real access pattern and verify the behavior on representative data.

## Solved questions

1. **What does this operation do?** find and findOne retrieve documents matching a filter.
2. **Why should request objects not be passed straight into a filter?** A caller could add unexpected fields or operators and alter which documents match.
3. **What is a stable sort?** A sort that includes a unique tie-breaker so records with equal primary values have deterministic order.

## Exercises with solved answers

### Exercise 1

Return only the title field for one task by id.

**Solution:** Use findOne({_id: taskId}, {projection: {title: 1}}).

### Exercise 2

Name one safety safeguard.

**Solution:** Validate filters, scope by owner, cap result size, and review affected counts for destructive operations.

## Coding challenge: Build a safe data helper

Write a paginated query for open tasks owned by a user.

**Solved solution:** Filter by ownerId and done false, sort by createdAt and _id, apply a bounded limit, and use a cursor or validated page token.

## Common mistakes

- Querying an entire collection unintentionally.
- Passing raw request objects to database methods.
- Deleting records without ownership checks.
- Paginating with an unstable sort.

## Key takeaways

- Use precise filters and projections.
- Bound and order results deliberately.
- Authorize every write and test empty and boundary cases.

| Previous: [Chapter 062 - Insert MongoDB Documents](./062-insert-mongodb-documents.md) | [Course home](../README.md) | Next: [Chapter 064 - Query MongoDB Documents](./064-query-mongodb-documents.md) |


## References

- [Find documents](https://www.mongodb.com/docs/drivers/node/current/crud/query/retrieve/)

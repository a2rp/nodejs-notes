# Chapter 064 - Query MongoDB Documents

| Previous: [Chapter 063 - Find MongoDB Documents](./063-find-mongodb-documents.md) | [Course home](../README.md) | Next: [Chapter 065 - Sort MongoDB Documents](./065-sort-mongodb-documents.md) |

**Section:** MongoDB CRUD  
**Prerequisites:** MongoDB connection and collection basics  
**Core idea:** MongoDB filters and operators select documents by field values and conditions.

## How it works

Use equality filters for common cases and operators such as comparison, membership, and logical conditions for more specific queries. Build filters from validated application values; do not accept arbitrary client-supplied query objects as database filters.

## Example: a bounded query

~~~js
const rows = await tasks.find({
  ownerId: 42,
  priority: { $gte: 2 },
  status: { $in: ["open", "paused"] }
}).toArray();
~~~

Keep filters explicit, validate every value, and limit results. Use repository functions to keep query details out of route handlers and to make tests straightforward.

## A second practical pattern

Test records that match, records that do not match, duplicate sort values, and invalid filter input. Add an index only when it supports a real access pattern and verify the behavior on representative data.

## Solved questions

1. **What does this operation do?** MongoDB filters and operators select documents by field values and conditions.
2. **Why should request objects not be passed straight into a filter?** A caller could add unexpected fields or operators and alter which documents match.
3. **What is a stable sort?** A sort that includes a unique tie-breaker so records with equal primary values have deterministic order.

## Exercises with solved answers

### Exercise 1

Find products with price between 10 and 50.

**Solution:** Use { price: { $gte: 10, $lte: 50 } }.

### Exercise 2

Name one safety safeguard.

**Solution:** Validate filters, scope by owner, cap result size, and review affected counts for destructive operations.

## Coding challenge: Build a safe data helper

Implement a safe filter builder for optional status and minimum priority.

**Solved solution:** Start from an empty object, add only known fields after validating each input, and use fixed MongoDB operators. Never pass an arbitrary request object directly into find.

## Common mistakes

- Querying an entire collection unintentionally.
- Passing raw request objects to database methods.
- Deleting records without ownership checks.
- Paginating with an unstable sort.

## Key takeaways

- Use precise filters and projections.
- Bound and order results deliberately.
- Authorize every write and test empty and boundary cases.

| Previous: [Chapter 063 - Find MongoDB Documents](./063-find-mongodb-documents.md) | [Course home](../README.md) | Next: [Chapter 065 - Sort MongoDB Documents](./065-sort-mongodb-documents.md) |


## References

- [Query documents](https://www.mongodb.com/docs/manual/tutorial/query-documents/)

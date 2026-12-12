# Chapter 065 - Sort MongoDB Documents

| Previous: [Chapter 064 - Query MongoDB Documents](./064-query-mongodb-documents.md) | [Course home](../README.md) | Next: [Chapter 066 - Delete MongoDB Documents](./066-delete-mongodb-documents.md) |

**Section:** MongoDB CRUD  
**Prerequisites:** MongoDB connection and collection basics  
**Core idea:** sort defines document order and can combine keys with ascending or descending directions.

## How it works

A stable unique tie-breaker helps pagination remain predictable when primary sort values match. Indexes can support common sort patterns. Measure performance with realistic data and inspect the query plan when a query grows slow.

## Example: a bounded query

~~~js
const rows = await tasks.find({ ownerId: 42 })
  .sort({ createdAt: -1, _id: -1 })
  .limit(20)
  .toArray();
~~~

Keep filters explicit, validate every value, and limit results. Use repository functions to keep query details out of route handlers and to make tests straightforward.

## A second practical pattern

Test records that match, records that do not match, duplicate sort values, and invalid filter input. Add an index only when it supports a real access pattern and verify the behavior on representative data.

## Solved questions

1. **What does this operation do?** sort defines document order and can combine keys with ascending or descending directions.
2. **Why should request objects not be passed straight into a filter?** A caller could add unexpected fields or operators and alter which documents match.
3. **What is a stable sort?** A sort that includes a unique tie-breaker so records with equal primary values have deterministic order.

## Exercises with solved answers

### Exercise 1

Sort by priority descending and then title ascending.

**Solution:** Use sort({ priority: -1, title: 1 }).

### Exercise 2

Name one safety safeguard.

**Solution:** Validate filters, scope by owner, cap result size, and review affected counts for destructive operations.

## Coding challenge: Build a safe data helper

Allow sorting by a client-selected field from an approved list.

**Solved solution:** Map approved names to fixed sort objects, choose a safe default for unknown values, then use the chosen sort with a maximum result limit.

## Common mistakes

- Querying an entire collection unintentionally.
- Passing raw request objects to database methods.
- Deleting records without ownership checks.
- Paginating with an unstable sort.

## Key takeaways

- Use precise filters and projections.
- Bound and order results deliberately.
- Authorize every write and test empty and boundary cases.

| Previous: [Chapter 064 - Query MongoDB Documents](./064-query-mongodb-documents.md) | [Course home](../README.md) | Next: [Chapter 066 - Delete MongoDB Documents](./066-delete-mongodb-documents.md) |


## References

- [Sort query results](https://www.mongodb.com/docs/manual/reference/method/cursor.sort/)

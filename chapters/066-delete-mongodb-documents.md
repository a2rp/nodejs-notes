# Chapter 066 - Delete MongoDB Documents

| Previous: [Chapter 065 - Sort MongoDB Documents](./065-sort-mongodb-documents.md) | [Course home](../README.md) | Next: [Chapter 067 - Remove a MongoDB Collection](./067-remove-a-mongodb-collection.md) |

**Section:** MongoDB CRUD  
**Prerequisites:** MongoDB connection and collection basics  
**Core idea:** Delete operations remove documents matching a filter; a precise filter is essential.

## How it works

Constrain deletion with the document id and ownership. deleteOne removes at most one matching document; deleteMany may remove a large set. For important data, consider soft deletion and audit needs. Confirm the result and never expose arbitrary deletion filters.

## Example: a bounded query

~~~js
const result = await tasks.deleteOne({
  _id: taskId,
  ownerId: authenticatedUserId
});
console.log(result.deletedCount);
~~~

Keep filters explicit, validate every value, and limit results. Use repository functions to keep query details out of route handlers and to make tests straightforward.

## A second practical pattern

Test records that match, records that do not match, duplicate sort values, and invalid filter input. Add an index only when it supports a real access pattern and verify the behavior on representative data.

## Solved questions

1. **What does this operation do?** Delete operations remove documents matching a filter; a precise filter is essential.
2. **Why should request objects not be passed straight into a filter?** A caller could add unexpected fields or operators and alter which documents match.
3. **What is a stable sort?** A sort that includes a unique tie-breaker so records with equal primary values have deterministic order.

## Exercises with solved answers

### Exercise 1

Why include ownerId in the delete filter?

**Solution:** It ensures the authenticated user can delete only their own document.

### Exercise 2

Name one safety safeguard.

**Solution:** Validate filters, scope by owner, cap result size, and review affected counts for destructive operations.

## Coding challenge: Build a safe data helper

Delete all completed tasks older than a chosen date for one owner.

**Solved solution:** Validate the owner and date, then use deleteMany with ownerId, done true, and createdAt less-than the date. Review affected count and test with a small fixture before broad use.

## Common mistakes

- Querying an entire collection unintentionally.
- Passing raw request objects to database methods.
- Deleting records without ownership checks.
- Paginating with an unstable sort.

## Key takeaways

- Use precise filters and projections.
- Bound and order results deliberately.
- Authorize every write and test empty and boundary cases.

| Previous: [Chapter 065 - Sort MongoDB Documents](./065-sort-mongodb-documents.md) | [Course home](../README.md) | Next: [Chapter 067 - Remove a MongoDB Collection](./067-remove-a-mongodb-collection.md) |


## References

- [Delete documents](https://www.mongodb.com/docs/drivers/node/current/crud/delete/)

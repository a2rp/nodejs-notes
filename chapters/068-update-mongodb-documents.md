# Chapter 068 - Update MongoDB Documents

| Previous: [Chapter 067 - Remove a MongoDB Collection](./067-remove-a-mongodb-collection.md) | [Course home](../README.md) | Next: [Chapter 069 - Limit MongoDB Results](./069-limit-mongodb-results.md) |

**Section:** MongoDB CRUD  
**Prerequisites:** MongoDB queries, filters, and collection design  
**Core idea:** Update operations modify fields in documents that match a filter.

## How it works

Use update operators such as $set to change selected fields without replacing the entire document. Scope by identifier and owner, validate updates, and inspect matched and modified counts. Avoid accepting arbitrary update operators from clients.

## Example: a focused operation

~~~js
const result = await tasks.updateOne(
  { _id: taskId, ownerId: authenticatedUserId },
  { $set: { title: newTitle, updatedAt: new Date() } }
);
console.log(result.matchedCount, result.modifiedCount);
~~~

Use application-level validation, owner-scoped filters, and a bounded result. Database permissions should match the task; an ordinary request should not have schema-administration powers.

## A second practical pattern

Test the expected update or removal against a disposable collection. Check the returned counts, no-match behavior, invalid input, and recovery plan. For joins, project only required fields and cap the pipeline output.

## Solved questions

1. **What is the key behavior?** Update operations modify fields in documents that match a filter.
2. **What safeguard matters most?** Use a precise filter, validate data, and restrict permissions.
3. **How can the app avoid excess work?** Bound results and test against realistic data sizes.

## Exercises with solved answers

### Exercise 1

What does $set do?

**Solution:** It assigns the specified values to selected fields while leaving other fields unchanged.

### Exercise 2

Name one case to test.

**Solution:** Test no matching document, invalid input, and a success case. For destructive work, test the migration in a disposable environment first.

## Coding challenge: Add a controlled database operation

Update a task's done value only when it belongs to the current user.

**Solved solution:** Validate done as a boolean and run updateOne with {_id, ownerId} plus {$set: {done, updatedAt: new Date()}}. Return not-found behavior when matchedCount is zero.

## Common mistakes

- Running destructive operations from an API endpoint.
- Updating a whole document when only one field should change.
- Allowing clients to choose arbitrary update operators.
- Returning unbounded related data.

## Key takeaways

- Scope every write and review its matched/modified counts.
- Validate client values and cap reads.
- Choose embedding, references, or lookup based on access patterns.

| Previous: [Chapter 067 - Remove a MongoDB Collection](./067-remove-a-mongodb-collection.md) | [Course home](../README.md) | Next: [Chapter 069 - Limit MongoDB Results](./069-limit-mongodb-results.md) |


## References

- [Update documents](https://www.mongodb.com/docs/drivers/node/current/crud/update/)

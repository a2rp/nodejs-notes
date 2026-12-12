# Chapter 069 - Limit MongoDB Results

| Previous: [Chapter 068 - Update MongoDB Documents](./068-update-mongodb-documents.md) | [Course home](../README.md) | Next: [Chapter 070 - Relate MongoDB Collections](./070-relate-mongodb-collections.md) |

**Section:** MongoDB CRUD  
**Prerequisites:** MongoDB queries, filters, and collection design  
**Core idea:** A cursor limit caps documents returned from a query and protects resources.

## How it works

Always bound user-driven list results. Validate requested page and maximum size. skip is convenient for small offsets but can become costly for large collections; use cursor-based pagination with a stable indexed key for deep pages.

## Example: a focused operation

~~~js
const rows = await tasks.find({ ownerId: 42 })
  .sort({ createdAt: -1, _id: -1 })
  .skip(40)
  .limit(20)
  .toArray();
~~~

Use application-level validation, owner-scoped filters, and a bounded result. Database permissions should match the task; an ordinary request should not have schema-administration powers.

## A second practical pattern

Test the expected update or removal against a disposable collection. Check the returned counts, no-match behavior, invalid input, and recovery plan. For joins, project only required fields and cap the pipeline output.

## Solved questions

1. **What is the key behavior?** A cursor limit caps documents returned from a query and protects resources.
2. **What safeguard matters most?** Use a precise filter, validate data, and restrict permissions.
3. **How can the app avoid excess work?** Bound results and test against realistic data sizes.

## Exercises with solved answers

### Exercise 1

Why cap a requested page size?

**Solution:** To prevent a single request from loading excessive data and consuming database and application resources.

### Exercise 2

Name one case to test.

**Solution:** Test no matching document, invalid input, and a success case. For destructive work, test the migration in a disposable environment first.

## Coding challenge: Add a controlled database operation

Create a list helper with a default of 20 and a maximum of 100 results.

**Solved solution:** Parse and validate the requested size, use 20 when absent, clamp values to 100, sort stably, then apply limit before converting the cursor.

## Common mistakes

- Running destructive operations from an API endpoint.
- Updating a whole document when only one field should change.
- Allowing clients to choose arbitrary update operators.
- Returning unbounded related data.

## Key takeaways

- Scope every write and review its matched/modified counts.
- Validate client values and cap reads.
- Choose embedding, references, or lookup based on access patterns.

| Previous: [Chapter 068 - Update MongoDB Documents](./068-update-mongodb-documents.md) | [Course home](../README.md) | Next: [Chapter 070 - Relate MongoDB Collections](./070-relate-mongodb-collections.md) |


## References

- [Limit query results](https://www.mongodb.com/docs/manual/reference/method/cursor.limit/)

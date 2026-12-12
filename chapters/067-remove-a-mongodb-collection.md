# Chapter 067 - Remove a MongoDB Collection

| Previous: [Chapter 066 - Delete MongoDB Documents](./066-delete-mongodb-documents.md) | [Course home](../README.md) | Next: [Chapter 068 - Update MongoDB Documents](./068-update-mongodb-documents.md) |

**Section:** MongoDB schema operations  
**Prerequisites:** MongoDB queries, filters, and collection design  
**Core idea:** Dropping a collection removes its documents, indexes, and collection-level configuration.

## How it works

Dropping a collection is destructive and may be irreversible without a backup. Keep it out of public request handlers. Check the target environment and dependencies, back up data, and use a reviewed migration with controlled database permissions.

## Example: a focused operation

~~~js
// Run only in a reviewed migration or disposable test database.
const result = await database.dropCollection("temporary_import");
console.log("Collection removed:", result);
~~~

Use application-level validation, owner-scoped filters, and a bounded result. Database permissions should match the task; an ordinary request should not have schema-administration powers.

## A second practical pattern

Test the expected update or removal against a disposable collection. Check the returned counts, no-match behavior, invalid input, and recovery plan. For joins, project only required fields and cap the pipeline output.

## Solved questions

1. **What is the key behavior?** Dropping a collection removes its documents, indexes, and collection-level configuration.
2. **What safeguard matters most?** Use a precise filter, validate data, and restrict permissions.
3. **How can the app avoid excess work?** Bound results and test against realistic data sizes.

## Exercises with solved answers

### Exercise 1

Does dropping a collection preserve its indexes?

**Solution:** No. The collection and its indexes are removed.

### Exercise 2

Name one case to test.

**Solution:** Test no matching document, invalid input, and a success case. For destructive work, test the migration in a disposable environment first.

## Coding challenge: Add a controlled database operation

Plan a safe removal of an obsolete collection.

**Solved solution:** Verify no code reads or writes it, snapshot required data, test migration and recovery in a non-production environment, review the target, then run with restricted credentials and verify the result.

## Common mistakes

- Running destructive operations from an API endpoint.
- Updating a whole document when only one field should change.
- Allowing clients to choose arbitrary update operators.
- Returning unbounded related data.

## Key takeaways

- Scope every write and review its matched/modified counts.
- Validate client values and cap reads.
- Choose embedding, references, or lookup based on access patterns.

| Previous: [Chapter 066 - Delete MongoDB Documents](./066-delete-mongodb-documents.md) | [Course home](../README.md) | Next: [Chapter 068 - Update MongoDB Documents](./068-update-mongodb-documents.md) |


## References

- [Drop a collection](https://www.mongodb.com/docs/manual/reference/method/db.collection.drop/)

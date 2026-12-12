# Chapter 070 - Relate MongoDB Collections

| Previous: [Chapter 069 - Limit MongoDB Results](./069-limit-mongodb-results.md) | [Course home](../README.md) | Next: [Chapter 071 - Build a GraphQL API](./071-build-a-graphql-api.md) |

**Section:** MongoDB CRUD  
**Prerequisites:** MongoDB queries, filters, and collection design  
**Core idea:** Related MongoDB data can be stored together, referenced by identifiers, or combined with aggregation lookup.

## How it works

Embedding supports data that is read and updated together; references suit independently changing or shared entities. $lookup joins collections in an aggregation pipeline. Choose according to size, update patterns, and read patterns; avoid unbounded nested documents.

## Example: a focused operation

~~~js
const rows = await database.collection("orders").aggregate([
  { $match: { customerId: customerObjectId } },
  {
    $lookup: {
      from: "customers",
      localField: "customerId",
      foreignField: "_id",
      as: "customer"
    }
  },
  { $limit: 20 }
]).toArray();
~~~

Use application-level validation, owner-scoped filters, and a bounded result. Database permissions should match the task; an ordinary request should not have schema-administration powers.

## A second practical pattern

Test the expected update or removal against a disposable collection. Check the returned counts, no-match behavior, invalid input, and recovery plan. For joins, project only required fields and cap the pipeline output.

## Solved questions

1. **What is the key behavior?** Related MongoDB data can be stored together, referenced by identifiers, or combined with aggregation lookup.
2. **What safeguard matters most?** Use a precise filter, validate data, and restrict permissions.
3. **How can the app avoid excess work?** Bound results and test against realistic data sizes.

## Exercises with solved answers

### Exercise 1

When is embedding a reasonable choice?

**Solution:** When related data is small, bounded, and commonly read or updated together with its parent.

### Exercise 2

Name one case to test.

**Solution:** Test no matching document, invalid input, and a success case. For destructive work, test the migration in a disposable environment first.

## Coding challenge: Add a controlled database operation

Return recent orders with customer display names.

**Solved solution:** Match orders by a bounded date range, lookup customers by id, project only order fields and display name, sort newest first, and apply a limit.

## Common mistakes

- Running destructive operations from an API endpoint.
- Updating a whole document when only one field should change.
- Allowing clients to choose arbitrary update operators.
- Returning unbounded related data.

## Key takeaways

- Scope every write and review its matched/modified counts.
- Validate client values and cap reads.
- Choose embedding, references, or lookup based on access patterns.

| Previous: [Chapter 069 - Limit MongoDB Results](./069-limit-mongodb-results.md) | [Course home](../README.md) | Next: [Chapter 071 - Build a GraphQL API](./071-build-a-graphql-api.md) |


## References

- [MongoDB data modeling](https://www.mongodb.com/docs/manual/data-modeling/)

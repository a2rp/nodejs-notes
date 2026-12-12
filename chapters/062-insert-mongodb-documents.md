# Chapter 062 - Insert MongoDB Documents

| Previous: [Chapter 061 - Create a MongoDB Collection](./061-create-a-mongodb-collection.md) | [Course home](../README.md) | Next: [Chapter 063 - Find MongoDB Documents](./063-find-mongodb-documents.md) |

**Section:** MongoDB CRUD  
**Prerequisites:** JavaScript promises and a MongoDB client connection  
**Core idea:** Insert operations add one or more documents and return generated identifiers.

## How it works

Validate document fields before insertion. The driver can generate an ObjectId when one is not supplied. Use insertMany only when batch semantics are understood; decide whether partial successes are acceptable and avoid duplicate submissions when retries are possible.

## Example

~~~js
const result = await tasks.insertOne({
  ownerId: 42,
  title: "Review notes",
  done: false,
  createdAt: new Date()
});
console.log(result.insertedId);
~~~

Reuse one application client, bind query values through the driver API, and validate the application-level shape before storing documents. Keep database access in small repository functions.

## A second practical pattern

For each write, decide what happens on retries, duplicates, and partial failure. Add indexes for real query patterns and verify them with representative data rather than creating indexes without a reason.

## Solved questions

1. **What is the purpose of this operation?** Insert operations add one or more documents and return generated identifiers.
2. **What should be checked before storing data?** Required fields, types, allowed ranges, and ownership.
3. **How should the database client be managed?** Reuse it through the application lifecycle and close it during shutdown.

## Exercises with solved answers

### Exercise 1

How do you get the inserted document identifier?

**Solution:** Read result.insertedId from the insertOne result.

### Exercise 2

Name one data-quality safeguard.

**Solution:** Validate input in application code, define a collection validator, add a unique index where required, or combine these safeguards.

## Coding challenge: Add a safe database helper

Write a function that inserts a validated task and returns its id.

**Solved solution:** Require a non-empty title and a valid owner id, insert the document, and return result.insertedId. Handle duplicate or validation errors at a suitable boundary.

## Common mistakes

- Connecting once per request.
- Storing secrets in source control.
- Assuming flexible documents have a consistent shape.
- Ignoring duplicate, validation, and retry behavior.

## Key takeaways

- Manage the client for the whole app lifecycle.
- Keep document structure intentional.
- Validate data and plan indexes and retry behavior.

| Previous: [Chapter 061 - Create a MongoDB Collection](./061-create-a-mongodb-collection.md) | [Course home](../README.md) | Next: [Chapter 063 - Find MongoDB Documents](./063-find-mongodb-documents.md) |


## References

- [Insert documents](https://www.mongodb.com/docs/drivers/node/current/crud/insert/)

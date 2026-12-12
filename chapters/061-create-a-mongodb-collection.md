# Chapter 061 - Create a MongoDB Collection

| Previous: [Chapter 060 - Create a MongoDB Database](./060-create-a-mongodb-database.md) | [Course home](../README.md) | Next: [Chapter 062 - Insert MongoDB Documents](./062-insert-mongodb-documents.md) |

**Section:** MongoDB CRUD  
**Prerequisites:** JavaScript promises and a MongoDB client connection  
**Core idea:** A collection groups documents and can enforce validation rules and indexes.

## How it works

Document flexibility does not mean data should be unstructured. Define required fields and expected types where useful. Index frequently queried fields and choose indexes based on measured access patterns because indexes also consume storage and slow writes.

## Example

~~~js
const database = client.db("task_app");
await database.createCollection("tasks", {
  validator: {
    $jsonSchema: {
      bsonType: "object",
      required: ["title", "done"],
      properties: {
        title: { bsonType: "string" },
        done: { bsonType: "bool" }
      }
    }
  }
});
~~~

Reuse one application client, bind query values through the driver API, and validate the application-level shape before storing documents. Keep database access in small repository functions.

## A second practical pattern

For each write, decide what happens on retries, duplicates, and partial failure. Add indexes for real query patterns and verify them with representative data rather than creating indexes without a reason.

## Solved questions

1. **What is the purpose of this operation?** A collection groups documents and can enforce validation rules and indexes.
2. **What should be checked before storing data?** Required fields, types, allowed ranges, and ownership.
3. **How should the database client be managed?** Reuse it through the application lifecycle and close it during shutdown.

## Exercises with solved answers

### Exercise 1

Why define a validator for a collection?

**Solution:** It rejects documents that violate the expected shape and protects data quality across application code paths.

### Exercise 2

Name one data-quality safeguard.

**Solution:** Validate input in application code, define a collection validator, add a unique index where required, or combine these safeguards.

## Coding challenge: Add a safe database helper

Define a product document shape with required name and non-negative price.

**Solved solution:** Use JSON Schema validation requiring name as string and price as a numeric BSON type with minimum zero. Test both valid and invalid inserts.

## Common mistakes

- Connecting once per request.
- Storing secrets in source control.
- Assuming flexible documents have a consistent shape.
- Ignoring duplicate, validation, and retry behavior.

## Key takeaways

- Manage the client for the whole app lifecycle.
- Keep document structure intentional.
- Validate data and plan indexes and retry behavior.

| Previous: [Chapter 060 - Create a MongoDB Database](./060-create-a-mongodb-database.md) | [Course home](../README.md) | Next: [Chapter 062 - Insert MongoDB Documents](./062-insert-mongodb-documents.md) |


## References

- [MongoDB collections](https://www.mongodb.com/docs/manual/core/databases-and-collections/)

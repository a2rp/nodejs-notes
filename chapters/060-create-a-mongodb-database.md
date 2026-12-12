# Chapter 060 - Create a MongoDB Database

| Previous: [Chapter 059 - Connect Node.js to MongoDB](./059-connect-nodejs-to-mongodb.md) | [Course home](../README.md) | Next: [Chapter 061 - Create a MongoDB Collection](./061-create-a-mongodb-collection.md) |

**Section:** MongoDB CRUD  
**Prerequisites:** JavaScript promises and a MongoDB client connection  
**Core idea:** MongoDB databases hold collections of documents and are created when data is first stored.

## How it works

MongoDB can create a database and collection when a document is first written. Explicit creation is useful for setting validators, indexes, and collection options. Keep setup in a migration or provisioning step and separate it from ordinary request processing.

## Example

~~~js
const database = client.db("task_app");
const tasks = database.collection("tasks");
await tasks.insertOne({ title: "First task", done: false });
~~~

Reuse one application client, bind query values through the driver API, and validate the application-level shape before storing documents. Keep database access in small repository functions.

## A second practical pattern

For each write, decide what happens on retries, duplicates, and partial failure. Add indexes for real query patterns and verify them with representative data rather than creating indexes without a reason.

## Solved questions

1. **What is the purpose of this operation?** MongoDB databases hold collections of documents and are created when data is first stored.
2. **What should be checked before storing data?** Required fields, types, allowed ranges, and ownership.
3. **How should the database client be managed?** Reuse it through the application lifecycle and close it during shutdown.

## Exercises with solved answers

### Exercise 1

When might explicit collection creation be useful?

**Solution:** When setting schema validation, indexes, capped behavior, or other collection options before writes begin.

### Exercise 2

Name one data-quality safeguard.

**Solution:** Validate input in application code, define a collection validator, add a unique index where required, or combine these safeguards.

## Coding challenge: Add a safe database helper

Write a setup function that ensures an email uniqueness index.

**Solved solution:** Select the users collection and call createIndex({ email: 1 }, { unique: true }); handle duplicate existing values as a setup failure that needs correction.

## Common mistakes

- Connecting once per request.
- Storing secrets in source control.
- Assuming flexible documents have a consistent shape.
- Ignoring duplicate, validation, and retry behavior.

## Key takeaways

- Manage the client for the whole app lifecycle.
- Keep document structure intentional.
- Validate data and plan indexes and retry behavior.

| Previous: [Chapter 059 - Connect Node.js to MongoDB](./059-connect-nodejs-to-mongodb.md) | [Course home](../README.md) | Next: [Chapter 061 - Create a MongoDB Collection](./061-create-a-mongodb-collection.md) |


## References

- [MongoDB databases](https://www.mongodb.com/docs/manual/core/databases-and-collections/)

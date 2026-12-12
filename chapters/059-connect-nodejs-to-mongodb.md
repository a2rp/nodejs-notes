# Chapter 059 - Connect Node.js to MongoDB

| Previous: [Chapter 058 - Join MySQL Tables](./058-join-mysql-tables.md) | [Course home](../README.md) | Next: [Chapter 060 - Create a MongoDB Database](./060-create-a-mongodb-database.md) |

**Section:** MongoDB CRUD  
**Prerequisites:** JavaScript promises and a MongoDB client connection  
**Core idea:** A MongoDB driver lets Node.js connect to a server and work with databases, collections, and documents.

## How it works

Create a client with protected configuration, connect once for a long-running app, and reuse it. Close connections during process shutdown. Do not create a new connection for every request. Grant only the application permissions it needs.

## Example

~~~js
import { MongoClient } from "mongodb";

const client = new MongoClient(process.env.MONGODB_URI);

async function main() {
  await client.connect();
  const database = client.db("task_app");
  return database.collection("tasks");
}

main()
  .then(collection => console.log("Ready:", collection.collectionName))
  .catch(console.error)
  .finally(() => client.close());
~~~

Reuse one application client, bind query values through the driver API, and validate the application-level shape before storing documents. Keep database access in small repository functions.

## A second practical pattern

For each write, decide what happens on retries, duplicates, and partial failure. Add indexes for real query patterns and verify them with representative data rather than creating indexes without a reason.

## Solved questions

1. **What is the purpose of this operation?** A MongoDB driver lets Node.js connect to a server and work with databases, collections, and documents.
2. **What should be checked before storing data?** Required fields, types, allowed ranges, and ownership.
3. **How should the database client be managed?** Reuse it through the application lifecycle and close it during shutdown.

## Exercises with solved answers

### Exercise 1

Where should a MongoDB connection string be stored?

**Solution:** In protected server-side environment configuration, never in browser code or committed source.

### Exercise 2

Name one data-quality safeguard.

**Solution:** Validate input in application code, define a collection validator, add a unique index where required, or combine these safeguards.

## Coding challenge: Add a safe database helper

Write a startup function that connects and returns the tasks collection.

**Solved solution:** Construct MongoClient from a required environment value, await connect, select the database and collection, and ensure startup errors stop the app cleanly. Close the client on shutdown.

## Common mistakes

- Connecting once per request.
- Storing secrets in source control.
- Assuming flexible documents have a consistent shape.
- Ignoring duplicate, validation, and retry behavior.

## Key takeaways

- Manage the client for the whole app lifecycle.
- Keep document structure intentional.
- Validate data and plan indexes and retry behavior.

| Previous: [Chapter 058 - Join MySQL Tables](./058-join-mysql-tables.md) | [Course home](../README.md) | Next: [Chapter 060 - Create a MongoDB Database](./060-create-a-mongodb-database.md) |


## References

- [MongoDB Node.js driver](https://www.mongodb.com/docs/drivers/node/current/)

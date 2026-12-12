# Chapter 071 - Build a GraphQL API

| Previous: [Chapter 070 - Relate MongoDB Collections](./070-relate-mongodb-collections.md) | [Course home](../README.md) | Next: [Chapter 072 - Add Realtime Events with Socket.IO](./072-add-realtime-events-with-socketio.md) |

**Section:** API styles  
**Prerequisites:** HTTP APIs, asynchronous JavaScript, and error handling  
**Core idea:** GraphQL lets a client request a typed selection of fields through a schema and resolver functions.

## How it works

A schema defines the public contract; resolvers fetch or compute values. Enforce authentication and authorization inside resolvers or shared data-access boundaries. Add query depth, complexity, and pagination limits to prevent expensive requests. Avoid exposing internal database documents directly.

## Example

~~~js
const typeDefs = `
  type Task { id: ID!, title: String!, done: Boolean! }
  type Query { task(id: ID!): Task }
`;

const resolvers = {
  Query: {
    task: async (_, { id }, context) => context.tasks.findById(id)
  }
};
~~~

Production code needs explicit authentication, authorization, limits, validation, and cleanup. Keep this example focused on the concept and build those controls before exposing it to real users.

## A second practical pattern

Write down the expected message or failure shape and test both sides of the connection. For debugging, preserve a safe reproduction and verify the fix with a regression check. For APIs, keep the schema and public contract smaller than internal data.

## Solved questions

1. **What is the main concept?** GraphQL lets a client request a typed selection of fields through a schema and resolver functions.
2. **What should be validated?** Every request, event, message, and identity that crosses a trust boundary.
3. **How do you know a fix worked?** Repeat the original reproduction and run a regression test.

## Exercises with solved answers

### Exercise 1

Where should authorization be checked for a private task?

**Solution:** On the server in the resolver or shared service/data layer, using the authenticated identity.

### Exercise 2

Name one failure or abuse case to test.

**Solution:** Test unauthenticated access, invalid payload, oversized input, disconnects, or intermittent dependency failure as appropriate.

## Coding challenge: Build a small verified feature

Design a query that lists a user's tasks with a bounded page size.

**Solved solution:** Define typed arguments and result fields, require an authenticated context, cap the requested size, and query only records owned by that user.

## Common mistakes

- Trusting a client because it is connected.
- Omitting limits on messages, queries, or connections.
- Debugging production through a publicly exposed inspector.
- Fixing symptoms without reproducing them.

## Key takeaways

- Treat all incoming data as untrusted.
- Apply authorization and resource limits.
- Reproduce, observe, fix, and verify.

| Previous: [Chapter 070 - Relate MongoDB Collections](./070-relate-mongodb-collections.md) | [Course home](../README.md) | Next: [Chapter 072 - Add Realtime Events with Socket.IO](./072-add-realtime-events-with-socketio.md) |


## References

- [GraphQL documentation](https://graphql.org/learn/)

# Chapter 038 - Add TypeScript to a Project

| Previous: [Chapter 037 - Manage Node.js Processes](./037-manage-node-processes.md) | [Course home](../README.md) | Next: [Chapter 039 - Strengthen Types with TypeScript](./039-strengthen-types-with-typescript.md) |

**Section:** Runtime and tooling  
**Prerequisites:** Node.js basics and JavaScript functions  
**Core idea:** TypeScript checks types during development and emits JavaScript for Node.js to execute.

## How it works

Node.js executes JavaScript, so TypeScript must be compiled or run through a compatible development tool. Start with a strict configuration, define scripts for type checking and building, and do not assume types validate incoming network data at runtime.

## Example

~~~ts
type User = {
  id: number;
  name: string;
  email?: string;
};

function label(user: User): string {
  return user.email
    ? user.name + " <" + user.email + ">"
    : user.name;
}

console.log(label({ id: 1, name: "Nia" }));
~~~

Separate configuration from program logic. Keep commands repeatable and use one small example to confirm each new tool or feature before applying it to a complete application.

## A practical second step

Add a focused test or check around the behavior. Include a normal input, a missing or invalid input, and a failure path. Keep useful messages for developers while avoiding exposure of secrets or machine-specific information.

## Solved questions

1. **What is the purpose of this topic?** TypeScript checks types during development and emits JavaScript for Node.js to execute.
2. **What is one important limitation?** Static configuration or type declarations do not replace runtime validation of external values.
3. **How should a team adopt this tool?** Document its command, keep configuration shared, and run the same check locally and in CI.

## Exercises with solved answers

### Exercise 1

Make an optional phone property in a User type.

**Solution:** Add phone?: string to the type.

### Exercise 2

Name one check to run before committing.

**Solution:** Run the relevant project script and inspect the exit status. Fix errors rather than suppressing them without a reason.

## Coding challenge: Add the topic to a project

Create a typed function that accepts an array of numbers and returns the largest value or undefined for an empty array.

**Solved solution:** Use a number array parameter and number | undefined return type. Check length first, then loop while tracking the maximum.

## Common mistakes

- Assuming environment or type declarations prove external input is valid.
- Adding tooling without documenting how to run it.
- Ignoring failing checks or hiding errors.

## Key takeaways

- Keep setup repeatable and team-visible.
- Validate values at runtime boundaries.
- Use automated checks as feedback, not as a substitute for understanding.

| Previous: [Chapter 037 - Manage Node.js Processes](./037-manage-node-processes.md) | [Course home](../README.md) | Next: [Chapter 039 - Strengthen Types with TypeScript](./039-strengthen-types-with-typescript.md) |


## References

- [TypeScript documentation](https://www.typescriptlang.org/docs/)

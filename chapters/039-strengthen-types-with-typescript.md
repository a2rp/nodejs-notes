# Chapter 039 - Strengthen Types with TypeScript

| Previous: [Chapter 038 - Add TypeScript to a Project](./038-add-typescript-to-a-project.md) | [Course home](../README.md) | Next: [Chapter 040 - Keep Code Style Consistent](./040-keep-code-style-consistent.md) |

**Section:** Runtime and tooling  
**Prerequisites:** Node.js basics and JavaScript functions  
**Core idea:** Generics, unions, narrowing, and utility types let TypeScript model reusable code without losing useful type information.

## How it works

A discriminated union makes success and failure shapes explicit. Narrowing checks the discriminant before accessing branch-specific fields. Generics preserve a relationship between input and output types. Use unknown at untrusted boundaries and validate it before treating it as a domain type.

## Example

~~~ts
type Result<T> =
  | { ok: true; value: T }
  | { ok: false; message: string };

function unwrap<T>(result: Result<T>): T {
  if (result.ok) return result.value;
  throw new Error(result.message);
}

const count = unwrap<number>({ ok: true, value: 3 });
~~~

Separate configuration from program logic. Keep commands repeatable and use one small example to confirm each new tool or feature before applying it to a complete application.

## A practical second step

Add a focused test or check around the behavior. Include a normal input, a missing or invalid input, and a failure path. Keep useful messages for developers while avoiding exposure of secrets or machine-specific information.

## Solved questions

1. **What is the purpose of this topic?** Generics, unions, narrowing, and utility types let TypeScript model reusable code without losing useful type information.
2. **What is one important limitation?** Static configuration or type declarations do not replace runtime validation of external values.
3. **How should a team adopt this tool?** Document its command, keep configuration shared, and run the same check locally and in CI.

## Exercises with solved answers

### Exercise 1

Why is unknown safer than any for external data?

**Solution:** unknown requires validation or narrowing before operations; any disables meaningful checks.

### Exercise 2

Name one check to run before committing.

**Solution:** Run the relevant project script and inspect the exit status. Fix errors rather than suppressing them without a reason.

## Coding challenge: Add the topic to a project

Model a paginated response generic over its item type.

**Solved solution:** Define Page<T> with items: T[], page: number, and total: number. Use it with multiple data types and validate parsed JSON at runtime.

## Common mistakes

- Assuming environment or type declarations prove external input is valid.
- Adding tooling without documenting how to run it.
- Ignoring failing checks or hiding errors.

## Key takeaways

- Keep setup repeatable and team-visible.
- Validate values at runtime boundaries.
- Use automated checks as feedback, not as a substitute for understanding.

| Previous: [Chapter 038 - Add TypeScript to a Project](./038-add-typescript-to-a-project.md) | [Course home](../README.md) | Next: [Chapter 040 - Keep Code Style Consistent](./040-keep-code-style-consistent.md) |


## References

- [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html)

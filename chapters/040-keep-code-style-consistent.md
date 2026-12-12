# Chapter 040 - Keep Code Style Consistent

| Previous: [Chapter 039 - Strengthen Types with TypeScript](./039-strengthen-types-with-typescript.md) | [Course home](../README.md) | Next: [Chapter 041 - Choose a Node Framework](./041-choose-a-node-framework.md) |

**Section:** Runtime and tooling  
**Prerequisites:** Node.js basics and JavaScript functions  
**Core idea:** Linters and formatters catch common mistakes and keep team code consistent.

## How it works

A linter can flag suspicious patterns; a formatter makes layout consistent. Keep configuration in the repository so contributors use the same rules. Run checks locally and in continuous integration. Avoid rules that nobody understands or can apply consistently.

## Example

~~~json
{
  "scripts": {
    "lint": "eslint .",
    "format": "prettier --write .",
    "format:check": "prettier --check ."
  }
}
~~~

Separate configuration from program logic. Keep commands repeatable and use one small example to confirm each new tool or feature before applying it to a complete application.

## A practical second step

Add a focused test or check around the behavior. Include a normal input, a missing or invalid input, and a failure path. Keep useful messages for developers while avoiding exposure of secrets or machine-specific information.

## Solved questions

1. **What is the purpose of this topic?** Linters and formatters catch common mistakes and keep team code consistent.
2. **What is one important limitation?** Static configuration or type declarations do not replace runtime validation of external values.
3. **How should a team adopt this tool?** Document its command, keep configuration shared, and run the same check locally and in CI.

## Exercises with solved answers

### Exercise 1

Which command checks formatting without rewriting files?

**Solution:** Use the configured check command, such as npm run format:check.

### Exercise 2

Name one check to run before committing.

**Solution:** Run the relevant project script and inspect the exit status. Fix errors rather than suppressing them without a reason.

## Coding challenge: Add the topic to a project

Add lint and formatting checks to a project workflow.

**Solved solution:** Install tools as development dependencies, add scripts and configuration, run them on the repository, fix findings, then execute both checks in CI.

## Common mistakes

- Assuming environment or type declarations prove external input is valid.
- Adding tooling without documenting how to run it.
- Ignoring failing checks or hiding errors.

## Key takeaways

- Keep setup repeatable and team-visible.
- Validate values at runtime boundaries.
- Use automated checks as feedback, not as a substitute for understanding.

| Previous: [Chapter 039 - Strengthen Types with TypeScript](./039-strengthen-types-with-typescript.md) | [Course home](../README.md) | Next: [Chapter 041 - Choose a Node Framework](./041-choose-a-node-framework.md) |


## References

- [ESLint documentation](https://eslint.org/docs/latest/)

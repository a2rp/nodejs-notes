# Chapter 015 - Use ECMAScript Modules

| Previous: [Chapter 014 - Organize CommonJS Modules](./014-organize-commonjs-modules.md) | [Course home](../README.md) | Next: [Chapter 016 - Work with npm](./016-work-with-npm.md) |

**Section:** Modules  
**Core idea:** ECMAScript modules use explicit export and import syntax and support static module structure.

## Named exports

~~~js
// math.js
export function add(a, b) {
  return a + b;
}
export const version = "1.0";
~~~

~~~js
// app.js
import { add, version } from "./math.js";
console.log(version, add(4, 5));
~~~

Node recognizes ESM from the package configuration or file extension. Set type to module in package.json for .js files, or use .mjs.

## Default exports and renaming

~~~js
// greeting.js
export default function greet(name) {
  return "Hello, " + name;
}
~~~

~~~js
import welcome from "./greeting.js";
~~~

Named exports may be renamed: import { add as sum } from "./math.js". Relative ESM imports commonly include the extension.

## Dynamic import

~~~js
async function loadFeature() {
  const module = await import("./optional-feature.js");
  module.run();
}
~~~

Dynamic import returns a promise and is useful when a feature should load only on demand.

## Solved questions

1. **How do you enable ESM for .js files?** Set type to module in package.json.
2. **Can a default import choose its local name?** Yes.
3. **What does dynamic import return?** A promise for the module namespace.

## Exercises with solutions

### Exercise 1: Import one helper

**Solution:** Export it by name, then import it with matching braces.

### Exercise 2: Convert a CommonJS export

**Solution:** Replace module.exports with a named export and use an ESM import in the caller.

## Coding challenge: Price helper pair

~~~js
// price.js
export function withTax(amount, rate = 0.1) {
  return amount * (1 + rate);
}
~~~

~~~js
// main.js
import { withTax } from "./price.js";
console.log(withTax(100));
~~~

## Common mistakes

- Mixing CommonJS and ESM without understanding package boundaries.
- Omitting required extensions in relative ESM imports.
- Confusing named and default import syntax.

## Key takeaways

- ESM uses import and export.
- Configure module type intentionally.
- Dynamic import is asynchronous and loads on demand.

| Previous: [Chapter 014 - Organize CommonJS Modules](./014-organize-commonjs-modules.md) | [Course home](../README.md) | Next: [Chapter 016 - Work with npm](./016-work-with-npm.md) |


## References

- [ECMAScript modules](https://nodejs.org/api/esm.html)

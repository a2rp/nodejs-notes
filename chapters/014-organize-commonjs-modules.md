# Chapter 014 - Organize CommonJS Modules

| Previous: [Chapter 013 - Handle Errors](./013-handle-errors.md) | [Course home](../README.md) | Next: [Chapter 015 - Use ECMAScript Modules](./015-use-ecmascript-modules.md) |

**Section:** Modules  
**Core idea:** CommonJS divides a Node program into files. Each file has its own scope and explicitly exports values for other files.

## Export a function

~~~js
// math.js
function add(a, b) {
  return a + b;
}
module.exports = { add };
~~~

~~~js
// app.js
const { add } = require("./math");
console.log(add(2, 3));
~~~

Run node app.js from the project folder. A relative path begins with ./.

## Export several values

~~~js
// greetings.js
function hello(name) {
  return "Hello, " + name;
}
function goodbye(name) {
  return "Goodbye, " + name;
}
module.exports = { hello, goodbye };
~~~

~~~js
const greetings = require("./greetings");
console.log(greetings.hello("Mina"));
~~~

A module can export an object, function, class, or another value. Choose a small public interface.

## Import built-in and local modules

~~~js
const path = require("node:path");
const local = require("./helpers");
~~~

The node: prefix identifies Node built-ins. Installed package names are resolved separately from relative local paths.

## Solved questions

1. **What does require return?** The value assigned to module.exports.
2. **Why use separate files?** To group related code and define reusable interfaces.
3. **How does ./helper differ from helper?** The first is a relative local module; the second resolves as a package or built-in name.

## Exercises with solutions

### Exercise 1: Export a greeting

~~~js
// greeting.js
module.exports = name => "Welcome, " + name;
~~~

Import it with const greeting = require("./greeting").

### Exercise 2: Keep internal helpers private

**Solution:** Do not export implementation details unless another module needs them.

## Coding challenge: Calculator module

~~~js
function multiply(a, b) {
  return a * b;
}
function divide(a, b) {
  if (b === 0) throw new RangeError("Cannot divide by zero");
  return a / b;
}
module.exports = { multiply, divide };
~~~

## Common mistakes

- Forgetting a relative prefix on local require paths.
- Replacing module.exports and expecting old properties to remain.
- Exporting every internal helper.

## Key takeaways

- CommonJS uses require and module.exports.
- Each file has a separate module scope.
- Keep exported interfaces intentional and small.

| Previous: [Chapter 013 - Handle Errors](./013-handle-errors.md) | [Course home](../README.md) | Next: [Chapter 015 - Use ECMAScript Modules](./015-use-ecmascript-modules.md) |


## References

- [CommonJS modules](https://nodejs.org/api/modules.html)

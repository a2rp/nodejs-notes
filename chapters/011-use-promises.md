# Chapter 011 - Use Promises

| Previous: [Chapter 010 - ](./010-run-asynchronous-work.md) | [Course home](../README.md) | Next: [Chapter 012 - Use Async and Await](./012-use-async-and-await.md) |

**Section:** Asynchronous JavaScript  
**Prerequisites:** Chapter 010  
**Core idea:** A Promise represents an operation that may fulfill with a value or reject with a reason. Chain transformations with then and handle failures with catch.

## Create and consume a promise

~~~js
function wait(milliseconds) {
  return new Promise(resolve => {
    setTimeout(() => resolve("finished"), milliseconds);
  });
}

wait(100).then(result => console.log(result));
~~~

Reject when an operation cannot complete:

~~~js
function parsePositiveInteger(text) {
  const value = Number(text);
  if (!Number.isInteger(value) || value <= 0) {
    return Promise.reject(new Error("Expected a positive integer"));
  }
  return Promise.resolve(value);
}

parsePositiveInteger("4").then(console.log).catch(console.error);
~~~

## Chain operations

Return the next promise from then so the chain waits for it. A thrown error becomes a rejection handled by catch.

~~~js
loadUser()
  .then(user => loadOrders(user.id))
  .then(orders => console.log(orders.length))
  .catch(error => console.error("Request failed:", error.message));
~~~

## Coordinate multiple operations

~~~js
const results = await Promise.all([loadProfile(), loadSettings()]);
~~~

Promise.all rejects if any input rejects. Promise.allSettled waits for each outcome and returns status records; use it when partial results are useful.

## Quick questions with solved answers

1. **What are the two main Promise outcomes?** Fulfilled or rejected.
2. **How does an error reach catch in a chain?** A rejection or thrown error propagates to the next catch.
3. **When is Promise.allSettled useful?** When every result should be inspected even if some operations fail.

## Exercises with solved answers

### Exercise 1: Handle a rejected promise

**Solution:**

~~~js
Promise.reject(new Error("Unavailable"))
  .catch(error => console.log(error.message));
~~~

### Exercise 2: Transform a value

**Solution:**

~~~js
Promise.resolve(5).then(value => value * 2).then(console.log);
~~~

## Coding challenge: Load independent resources together

Wait for profile and preferences, return one combined object, and handle a failure.

**Solved solution:**

~~~js
Promise.all([loadProfile(), loadPreferences()])
  .then(([profile, preferences]) => ({ profile, preferences }))
  .then(console.log)
  .catch(error => console.error(error.message));
~~~

## Common mistakes

- Forgetting to return a promise from a then callback.
- Creating a promise around an operation that already returns one.
- Leaving a rejection unhandled.
- Using Promise.all when partial success should be preserved.

## Key takeaways

- Return values move through then chains.
- Rejections should be handled at an appropriate boundary.
- Choose Promise.all or Promise.allSettled based on failure semantics.

| Previous: [Chapter 010 - ](./010-run-asynchronous-work.md) | [Course home](../README.md) | Next: [Chapter 012 - Use Async and Await](./012-use-async-and-await.md) |


## References

- [Promises](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Using_promises)

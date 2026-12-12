# Chapter 106 - Choose Raspberry Pi Components

| Previous: [Chapter 105 - Control an RGB LED over WebSockets](./105-control-an-rgb-led-over-websockets.md) | [Course home](../README.md) | Next: [Chapter 107 - Review with a Node.js Exam](./107-review-with-a-nodejs-exam.md) |

**Section:** Hardware projects  
**Prerequisites:** GPIO basics, safe wiring, asynchronous JavaScript  
**Core idea:** Reliable hardware projects start with compatible components, a wiring plan, and tested power requirements.

## Before building

Check component voltage, current, logic-level compatibility, pin function, resistor values, power supply capacity, and wiring before connecting anything. Keep a parts list and pin map. Test one component at a time and power down before rewiring.

## Example

~~~js
const projectPlan = {
  boardModel: "record exact revision",
  gpioNumbering: "record library convention",
  components: ["LED", "resistor", "button"],
  powerBudget: "check board and component limits",
  safeShutdown: "outputs off and pins closed"
};
console.log(projectPlan);
~~~

Hardware library calls differ by board and version, so connect this logic through the adapter chosen for the exact device. Verify voltage, current, pin numbering, and cleanup before energizing the circuit.

## A second practical pattern

Test the logic on a computer with a fake GPIO adapter. Then connect one output, verify it, and add the next component. For network control, begin on a trusted local network and still require authentication and validation.

## Solved questions

1. **What is the key idea?** Reliable hardware projects start with compatible components, a wiring plan, and tested power requirements.
2. **What should the program do on shutdown?** Put outputs in a safe state and release the pins.
3. **What must a remote command include?** A validated, authorized request using a narrowly defined schema.

## Exercises with solved answers

### Exercise 1

Why use one resistor per LED channel in an RGB LED?

**Solution:** Each channel needs current limiting; a shared resistor can cause uneven color behavior and unsafe current.

### Exercise 2

Name one physical safety check.

**Solution:** Check voltage/current limits, resistor values, pin mode, polarity, and power supply capacity before connecting.

## Coding challenge: Extend the hardware project

Create a bill of materials for a button-controlled RGB project.

**Solved solution:** List the exact board and revision, RGB LED type, three suitable resistors, button, jumper wires, breadboard, compatible power supply, GPIO library, and a pin-by-pin wiring diagram with current/voltage checks.

## Common mistakes

- Driving an LED without current limiting.
- Assuming GPIO numbering or PWM support is identical on every board.
- Accepting unauthenticated network commands.
- Leaving outputs active after failure.

## Key takeaways

- Verify the exact board and component electrical limits.
- Keep hardware calls behind a small adapter.
- Validate remote inputs and make shutdown safe.

| Previous: [Chapter 105 - Control an RGB LED over WebSockets](./105-control-an-rgb-led-over-websockets.md) | [Course home](../README.md) | Next: [Chapter 107 - Review with a Node.js Exam](./107-review-with-a-nodejs-exam.md) |


## References

- [Raspberry Pi hardware documentation](https://www.raspberrypi.com/documentation/computers/)

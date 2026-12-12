# Chapter 099 - Start Raspberry Pi Projects

| Previous: [Chapter 098 - Build a Complete Node.js Service](./098-build-a-complete-nodejs-service.md) | [Course home](../README.md) | Next: [Chapter 100 - Understand GPIO Pins](./100-understand-gpio-pins.md) |

**Section:** Hardware projects  
**Prerequisites:** Basic Node.js, GPIO concepts, and safe wiring  
**Core idea:** A Raspberry Pi can run Node.js programs that communicate with sensors, switches, and output devices.

## Before connecting hardware

Hardware projects combine software with electrical wiring. Match the board pinout to the correct GPIO numbering mode, use the board's supported GPIO library, and keep voltages within the board's limits. Never connect a component before checking its current and voltage requirements.

Board models and GPIO libraries can differ. The sample below uses a small adapter interface to make the logic clear; connect that interface to the supported GPIO library for the exact board and pin numbering mode you are using. Follow electrical limits for your board and components.

## Example

~~~js
console.log({
  platform: process.platform,
  architecture: process.arch,
  node: process.version
});
~~~

Use a current-limiting resistor for an LED, avoid connecting a GPIO pin directly to a power source, and test with low-risk components before adding motors or relays.

## A second practical pattern

Separate hardware setup from program logic. Inject a GPIO adapter into a function so the logic can be tested with a fake adapter on a computer before attaching the board.

## Solved questions

1. **What does the circuit teach?** A Raspberry Pi can run Node.js programs that communicate with sensors, switches, and output devices.
2. **Why use an adapter?** Board-specific I/O remains separate from reusable program logic.
3. **What should happen during shutdown?** Turn outputs to a safe state and release pins.

## Exercises with solved answers

### Exercise 1

Why must you check a component's voltage before wiring it?

**Solution:** Incorrect voltage can damage the board or component and may create a safety hazard.

### Exercise 2

Name one hardware safety check.

**Solution:** Verify the exact pin numbering and board voltage/current limits before connecting a component.

## Coding challenge: Extend the circuit

Plan a first Pi project that prints a sensor reading.

**Solved solution:** Choose a supported sensor and GPIO library, verify wiring and voltage, read the sensor at a bounded interval, validate the returned value, and handle missing hardware gracefully.

## Common mistakes

- Mixing physical header numbers with GPIO numbers.
- Skipping a current-limiting resistor for an LED.
- Using a busy wait that blocks Node's event loop.
- Leaving a pin active when the program stops.

## Key takeaways

- Board and library details matter; verify the exact hardware.
- Use safe electrical values and non-blocking timing.
- Reset outputs and close resources reliably.

| Previous: [Chapter 098 - Build a Complete Node.js Service](./098-build-a-complete-nodejs-service.md) | [Course home](../README.md) | Next: [Chapter 100 - Understand GPIO Pins](./100-understand-gpio-pins.md) |


## References

- [Raspberry Pi documentation](https://www.raspberrypi.com/documentation/)

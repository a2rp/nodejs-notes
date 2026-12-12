# Chapter 100 - Understand GPIO Pins

| Previous: [Chapter 099 - Start Raspberry Pi Projects](./099-start-raspberry-pi-projects.md) | [Course home](../README.md) | Next: [Chapter 101 - Blink an LED](./101-blink-an-led.md) |

**Section:** Hardware projects  
**Prerequisites:** Basic Node.js, GPIO concepts, and safe wiring  
**Core idea:** GPIO pins can read digital input or control digital output, subject to board-specific electrical limits.

## Before connecting hardware

GPIO numbering differs between physical header position and logical pin number. Use a pinout for the exact board revision. A GPIO pin is not a power supply; use resistors for LEDs and suitable drivers for motors or high-current devices.

Board models and GPIO libraries can differ. The sample below uses a small adapter interface to make the logic clear; connect that interface to the supported GPIO library for the exact board and pin numbering mode you are using. Follow electrical limits for your board and components.

## Example

~~~js
// Hardware adapter interface used by the later examples:
const gpio = {
  async openInput(pin) {},
  async openOutput(pin) {},
  async read(pin) {},
  async write(pin, value) {},
  async close(pin) {}
};
~~~

Use a current-limiting resistor for an LED, avoid connecting a GPIO pin directly to a power source, and test with low-risk components before adding motors or relays.

## A second practical pattern

Separate hardware setup from program logic. Inject a GPIO adapter into a function so the logic can be tested with a fake adapter on a computer before attaching the board.

## Solved questions

1. **What does the circuit teach?** GPIO pins can read digital input or control digital output, subject to board-specific electrical limits.
2. **Why use an adapter?** Board-specific I/O remains separate from reusable program logic.
3. **What should happen during shutdown?** Turn outputs to a safe state and release pins.

## Exercises with solved answers

### Exercise 1

What does a pull-up resistor do for an input pin?

**Solution:** It keeps the input at a known high level when no switch is actively driving it.

### Exercise 2

Name one hardware safety check.

**Solution:** Verify the exact pin numbering and board voltage/current limits before connecting a component.

## Coding challenge: Extend the circuit

Create a safe GPIO setup checklist.

**Solved solution:** Identify the board and numbering mode, verify voltage/current limits, choose the correct library, use a current-limiting resistor, avoid shorts, and close pins on shutdown.

## Common mistakes

- Mixing physical header numbers with GPIO numbers.
- Skipping a current-limiting resistor for an LED.
- Using a busy wait that blocks Node's event loop.
- Leaving a pin active when the program stops.

## Key takeaways

- Board and library details matter; verify the exact hardware.
- Use safe electrical values and non-blocking timing.
- Reset outputs and close resources reliably.

| Previous: [Chapter 099 - Start Raspberry Pi Projects](./099-start-raspberry-pi-projects.md) | [Course home](../README.md) | Next: [Chapter 101 - Blink an LED](./101-blink-an-led.md) |


## References

- [Raspberry Pi GPIO documentation](https://www.raspberrypi.com/documentation/computers/raspberry-pi.html#gpio)

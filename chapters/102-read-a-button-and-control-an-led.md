# Chapter 102 - Read a Button and Control an LED

| Previous: [Chapter 101 - Blink an LED](./101-blink-an-led.md) | [Course home](../README.md) | Next: [Chapter 103 - Build a Flowing LED Pattern](./103-build-a-flowing-led-pattern.md) |

**Section:** Hardware projects  
**Prerequisites:** Basic Node.js, GPIO concepts, and safe wiring  
**Core idea:** A button is a digital input; reading its state can control an output such as an LED.

## Before connecting hardware

Wire the button to ground or a supported logic level according to the selected pull-up/down configuration. Mechanical switches bounce, causing rapid transitions; debounce in software or hardware. The meaning of pressed may be low when using a pull-up input.

Board models and GPIO libraries can differ. The sample below uses a small adapter interface to make the logic clear; connect that interface to the supported GPIO library for the exact board and pin numbering mode you are using. Follow electrical limits for your board and components.

## Example

~~~js
const BUTTON_PIN = 27;
const LED_PIN = 17;

async function handleButton(gpio, pressed) {
  await gpio.write(LED_PIN, pressed ? 1 : 0);
}

async function setup(gpio) {
  await gpio.openInput(BUTTON_PIN, { pull: "up" });
  await gpio.openOutput(LED_PIN);
  // Register a board-library input callback and debounce it.
}
~~~

Use a current-limiting resistor for an LED, avoid connecting a GPIO pin directly to a power source, and test with low-risk components before adding motors or relays.

## A second practical pattern

Separate hardware setup from program logic. Inject a GPIO adapter into a function so the logic can be tested with a fake adapter on a computer before attaching the board.

## Solved questions

1. **What does the circuit teach?** A button is a digital input; reading its state can control an output such as an LED.
2. **Why use an adapter?** Board-specific I/O remains separate from reusable program logic.
3. **What should happen during shutdown?** Turn outputs to a safe state and release pins.

## Exercises with solved answers

### Exercise 1

What is switch bounce?

**Solution:** A physical button can produce several rapid electrical transitions during one press.

### Exercise 2

Name one hardware safety check.

**Solution:** Verify the exact pin numbering and board voltage/current limits before connecting a component.

## Coding challenge: Extend the circuit

Turn on an LED only while a debounced button is pressed.

**Solved solution:** Configure the input's pull mode, normalize active-low state, ignore transitions inside a short debounce window, write the LED state, and clean up both pins when stopping.

## Common mistakes

- Mixing physical header numbers with GPIO numbers.
- Skipping a current-limiting resistor for an LED.
- Using a busy wait that blocks Node's event loop.
- Leaving a pin active when the program stops.

## Key takeaways

- Board and library details matter; verify the exact hardware.
- Use safe electrical values and non-blocking timing.
- Reset outputs and close resources reliably.

| Previous: [Chapter 101 - Blink an LED](./101-blink-an-led.md) | [Course home](../README.md) | Next: [Chapter 103 - Build a Flowing LED Pattern](./103-build-a-flowing-led-pattern.md) |


## References

- [Raspberry Pi GPIO documentation](https://www.raspberrypi.com/documentation/computers/raspberry-pi.html#gpio)

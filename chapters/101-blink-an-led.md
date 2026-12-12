# Chapter 101 - Blink an LED

| Previous: [Chapter 100 - Understand GPIO Pins](./100-understand-gpio-pins.md) | [Course home](../README.md) | Next: [Chapter 102 - Read a Button and Control an LED](./102-read-a-button-and-control-an-led.md) |

**Section:** Hardware projects  
**Prerequisites:** Basic Node.js, GPIO concepts, and safe wiring  
**Core idea:** Blinking an LED combines a digital output with a timed loop and safe shutdown.

## Before connecting hardware

Place an appropriate resistor in series with the LED and verify anode/cathode orientation. Use asynchronous timing instead of a busy loop. A shutdown signal and finally block ensure the output is turned off and the pin is released.

Board models and GPIO libraries can differ. The sample below uses a small adapter interface to make the logic clear; connect that interface to the supported GPIO library for the exact board and pin numbering mode you are using. Follow electrical limits for your board and components.

## Example

~~~js
const LED_PIN = 17;
const delay = ms => new Promise(resolve => setTimeout(resolve, ms));

async function blink(gpio, signal) {
  await gpio.openOutput(LED_PIN);
  try {
    while (!signal.aborted) {
      await gpio.write(LED_PIN, 1);
      await delay(500);
      await gpio.write(LED_PIN, 0);
      await delay(500);
    }
  } finally {
    await gpio.write(LED_PIN, 0);
    await gpio.close(LED_PIN);
  }
}
~~~

Use a current-limiting resistor for an LED, avoid connecting a GPIO pin directly to a power source, and test with low-risk components before adding motors or relays.

## A second practical pattern

Separate hardware setup from program logic. Inject a GPIO adapter into a function so the logic can be tested with a fake adapter on a computer before attaching the board.

## Solved questions

1. **What does the circuit teach?** Blinking an LED combines a digital output with a timed loop and safe shutdown.
2. **Why use an adapter?** Board-specific I/O remains separate from reusable program logic.
3. **What should happen during shutdown?** Turn outputs to a safe state and release pins.

## Exercises with solved answers

### Exercise 1

Why put the output reset inside finally?

**Solution:** It runs whether the loop completes or throws, helping leave the LED off and pin released.

### Exercise 2

Name one hardware safety check.

**Solution:** Verify the exact pin numbering and board voltage/current limits before connecting a component.

## Coding challenge: Extend the circuit

Blink an LED three times, pause, and repeat until cancelled.

**Solved solution:** Use a bounded for loop for three on/off cycles, await a longer pause, check an AbortSignal between cycles, and reset/close the output in finally.

## Common mistakes

- Mixing physical header numbers with GPIO numbers.
- Skipping a current-limiting resistor for an LED.
- Using a busy wait that blocks Node's event loop.
- Leaving a pin active when the program stops.

## Key takeaways

- Board and library details matter; verify the exact hardware.
- Use safe electrical values and non-blocking timing.
- Reset outputs and close resources reliably.

| Previous: [Chapter 100 - Understand GPIO Pins](./100-understand-gpio-pins.md) | [Course home](../README.md) | Next: [Chapter 102 - Read a Button and Control an LED](./102-read-a-button-and-control-an-led.md) |


## References

- [Raspberry Pi GPIO documentation](https://www.raspberrypi.com/documentation/computers/raspberry-pi.html#gpio)

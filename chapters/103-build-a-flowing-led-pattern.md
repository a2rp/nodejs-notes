# Chapter 103 - Build a Flowing LED Pattern

| Previous: [Chapter 102 - Read a Button and Control an LED](./102-read-a-button-and-control-an-led.md) | [Course home](../README.md) | Next: [Chapter 104 - Connect a Pi Web Server to WebSockets](./104-connect-a-pi-web-server-to-websockets.md) |

**Section:** Hardware projects  
**Prerequisites:** GPIO basics, safe wiring, asynchronous JavaScript  
**Core idea:** A flowing LED pattern sequences several outputs with non-blocking delays.

## Before building

Connect each LED through its own current-limiting resistor. Keep an explicit list of outputs and turn all of them off during cleanup. For a reverse sweep, iterate over the pins in reverse order. Validate that selected pins are output-capable on the exact board.

## Example

~~~js
const pins = [17, 18, 22, 23];
const delay = ms => new Promise(resolve => setTimeout(resolve, ms));

async function flow(gpio, signal) {
  for (const pin of pins) await gpio.openOutput(pin);
  try {
    while (!signal.aborted) {
      for (const pin of pins) {
        await gpio.write(pin, 1);
        await delay(100);
        await gpio.write(pin, 0);
      }
    }
  } finally {
    for (const pin of pins) {
      await gpio.write(pin, 0);
      await gpio.close(pin);
    }
  }
}
~~~

Hardware library calls differ by board and version, so connect this logic through the adapter chosen for the exact device. Verify voltage, current, pin numbering, and cleanup before energizing the circuit.

## A second practical pattern

Test the logic on a computer with a fake GPIO adapter. Then connect one output, verify it, and add the next component. For network control, begin on a trusted local network and still require authentication and validation.

## Solved questions

1. **What is the key idea?** A flowing LED pattern sequences several outputs with non-blocking delays.
2. **What should the program do on shutdown?** Put outputs in a safe state and release the pins.
3. **What must a remote command include?** A validated, authorized request using a narrowly defined schema.

## Exercises with solved answers

### Exercise 1

How can you make the pattern run backward?

**Solution:** Iterate over the pin list in reverse order after the forward pass.

### Exercise 2

Name one physical safety check.

**Solution:** Check voltage/current limits, resistor values, pin mode, polarity, and power supply capacity before connecting.

## Coding challenge: Extend the hardware project

Create a forward-and-backward LED sweep that can be cancelled.

**Solved solution:** Open all outputs, run an indexed forward loop then a reverse loop excluding duplicate endpoints, check cancellation between steps, and set every output low in finally.

## Common mistakes

- Driving an LED without current limiting.
- Assuming GPIO numbering or PWM support is identical on every board.
- Accepting unauthenticated network commands.
- Leaving outputs active after failure.

## Key takeaways

- Verify the exact board and component electrical limits.
- Keep hardware calls behind a small adapter.
- Validate remote inputs and make shutdown safe.

| Previous: [Chapter 102 - Read a Button and Control an LED](./102-read-a-button-and-control-an-led.md) | [Course home](../README.md) | Next: [Chapter 104 - Connect a Pi Web Server to WebSockets](./104-connect-a-pi-web-server-to-websockets.md) |


## References

- [Raspberry Pi GPIO documentation](https://www.raspberrypi.com/documentation/computers/raspberry-pi.html#gpio)

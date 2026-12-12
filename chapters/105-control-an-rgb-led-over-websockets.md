# Chapter 105 - Control an RGB LED over WebSockets

| Previous: [Chapter 104 - Connect a Pi Web Server to WebSockets](./104-connect-a-pi-web-server-to-websockets.md) | [Course home](../README.md) | Next: [Chapter 106 - Choose Raspberry Pi Components](./106-choose-raspberry-pi-components.md) |

**Section:** Hardware projects  
**Prerequisites:** GPIO basics, safe wiring, asynchronous JavaScript  
**Core idea:** An RGB LED combines red, green, and blue channels; pulse-width modulation can mix channel brightness.

## Before building

Confirm whether the component is common-anode or common-cathode and use the correct resistor per channel. GPIO PWM support varies by board. Clamp and validate each incoming brightness value, rate-limit updates, and use a driver when current exceeds pin limits.

## Example

~~~js
function validateColor(input) {
  const channels = ["red", "green", "blue"];
  const color = {};
  for (const channel of channels) {
    const value = Number(input?.[channel]);
    if (!Number.isInteger(value) || value < 0 || value > 255) {
      throw new RangeError("Each channel must be an integer from 0 to 255");
    }
    color[channel] = value;
  }
  return color;
}
~~~

Hardware library calls differ by board and version, so connect this logic through the adapter chosen for the exact device. Verify voltage, current, pin numbering, and cleanup before energizing the circuit.

## A second practical pattern

Test the logic on a computer with a fake GPIO adapter. Then connect one output, verify it, and add the next component. For network control, begin on a trusted local network and still require authentication and validation.

## Solved questions

1. **What is the key idea?** An RGB LED combines red, green, and blue channels; pulse-width modulation can mix channel brightness.
2. **What should the program do on shutdown?** Put outputs in a safe state and release the pins.
3. **What must a remote command include?** A validated, authorized request using a narrowly defined schema.

## Exercises with solved answers

### Exercise 1

How many independent color channels does RGB use?

**Solution:** Three: red, green, and blue.

### Exercise 2

Name one physical safety check.

**Solution:** Check voltage/current limits, resistor values, pin mode, polarity, and power supply capacity before connecting.

## Coding challenge: Extend the hardware project

Accept a WebSocket color command and safely update all three channels.

**Solved solution:** Validate a strict object with integer channel values in the 0â€“255 range, authorize the client, update each PWM output through the board adapter, and acknowledge the resulting color.

## Common mistakes

- Driving an LED without current limiting.
- Assuming GPIO numbering or PWM support is identical on every board.
- Accepting unauthenticated network commands.
- Leaving outputs active after failure.

## Key takeaways

- Verify the exact board and component electrical limits.
- Keep hardware calls behind a small adapter.
- Validate remote inputs and make shutdown safe.

| Previous: [Chapter 104 - Connect a Pi Web Server to WebSockets](./104-connect-a-pi-web-server-to-websockets.md) | [Course home](../README.md) | Next: [Chapter 106 - Choose Raspberry Pi Components](./106-choose-raspberry-pi-components.md) |


## References

- [WebSocket API](https://developer.mozilla.org/en-US/docs/Web/API/WebSockets_API)

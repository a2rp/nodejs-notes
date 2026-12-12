# Chapter 104 - Connect a Pi Web Server to WebSockets

| Previous: [Chapter 103 - Build a Flowing LED Pattern](./103-build-a-flowing-led-pattern.md) | [Course home](../README.md) | Next: [Chapter 105 - Control an RGB LED over WebSockets](./105-control-an-rgb-led-over-websockets.md) |

**Section:** Hardware projects  
**Prerequisites:** GPIO basics, safe wiring, asynchronous JavaScript  
**Core idea:** A WebSocket can send browser commands to a server that safely controls a physical output.

## Before building

Authenticate clients, validate each event, and restrict who may control the board. Do not expose a hardware-control service directly to an untrusted network. Add rate limits, safe default output states, and a manual shutdown path.

## Example

~~~js
// Illustrative server-side event handler:
socket.on("led:set", async message => {
  if (message?.state !== "on" && message?.state !== "off") {
    return socket.emit("led:error", { message: "Invalid state" });
  }
  await gpio.write(LED_PIN, message.state === "on" ? 1 : 0);
  socket.emit("led:state", { state: message.state });
});
~~~

Hardware library calls differ by board and version, so connect this logic through the adapter chosen for the exact device. Verify voltage, current, pin numbering, and cleanup before energizing the circuit.

## A second practical pattern

Test the logic on a computer with a fake GPIO adapter. Then connect one output, verify it, and add the next component. For network control, begin on a trusted local network and still require authentication and validation.

## Solved questions

1. **What is the key idea?** A WebSocket can send browser commands to a server that safely controls a physical output.
2. **What should the program do on shutdown?** Put outputs in a safe state and release the pins.
3. **What must a remote command include?** A validated, authorized request using a narrowly defined schema.

## Exercises with solved answers

### Exercise 1

Why is authentication required before accepting LED-control messages?

**Solution:** Without it, anyone who can connect could manipulate the physical device.

### Exercise 2

Name one physical safety check.

**Solution:** Check voltage/current limits, resistor values, pin mode, polarity, and power supply capacity before connecting.

## Coding challenge: Extend the hardware project

Add an LED status event and an authorization check.

**Solved solution:** Authenticate during connection, verify permission for the device, accept only a fixed command schema, write the output, and emit a state confirmation without trusting claimed status.

## Common mistakes

- Driving an LED without current limiting.
- Assuming GPIO numbering or PWM support is identical on every board.
- Accepting unauthenticated network commands.
- Leaving outputs active after failure.

## Key takeaways

- Verify the exact board and component electrical limits.
- Keep hardware calls behind a small adapter.
- Validate remote inputs and make shutdown safe.

| Previous: [Chapter 103 - Build a Flowing LED Pattern](./103-build-a-flowing-led-pattern.md) | [Course home](../README.md) | Next: [Chapter 105 - Control an RGB LED over WebSockets](./105-control-an-rgb-led-over-websockets.md) |


## References

- [WebSocket API](https://developer.mozilla.org/en-US/docs/Web/API/WebSockets_API)

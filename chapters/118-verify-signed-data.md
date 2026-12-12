# Chapter 118 - Verify Signed Data

| Previous: [Chapter 117 - Sign Data with a Private Key](./117-sign-data-with-a-private-key.md) | [Course home](../README.md) | Next: [Chapter 119 - Work with Network Sockets](./119-use-network-sockets.md) |

**Section:** Crypto reference  
**Prerequisites:** Buffers and basic public/private key concepts  
**Core idea:** Signature verification checks that data matches a signature and a supplied public key.

## How it works

Verification must use the exact same bytes that were signed and a public key whose identity is trusted. Reject invalid signatures before acting on the data. Do not silently continue after verification failure or accept keys supplied alongside untrusted content.

## Example

~~~js
const { verify } = require("node:crypto");

const valid = verify(
  "sha256",
  Buffer.from("release manifest"),
  publicKey,
  signature
);

if (!valid) throw new Error("Signature verification failed");
~~~

The example assumes key material or configuration has already been securely loaded. Never paste private keys or live secrets into source files, logs, or public responses.

## A second practical pattern

Version the message format, keep the exact bytes or canonical serialization stable, and define key rotation and revocation. Test valid, altered, malformed, expired, and unknown-key cases.

## Solved questions

1. **What security property does this provide?** Signature verification checks that data matches a signature and a supplied public key.
2. **What must remain private or trusted?** Secret keys must remain private; verification keys must be authenticated to the expected signer.
3. **What happens after a failed check?** Reject the data and do not perform the protected action.

## Exercises with solved answers

### Exercise 1

What must be trusted besides the signature bytes?

**Solution:** The public key and the process that binds it to the expected signer.

### Exercise 2

Name one replay or key-management concern.

**Solution:** Use timestamps/nonces where appropriate, track key identifiers, and maintain rotation and revocation procedures.

## Coding challenge: Apply the primitive safely

Verify a downloaded configuration before applying it.

**Solved solution:** Load the configuration bytes and signature, select a public key from a trusted key store, verify the exact bytes, reject on false, then parse and validate the data only after signature verification.

## Common mistakes

- Confusing hashing, encryption, HMAC, and signatures.
- Trusting a public key supplied by the same untrusted source as the signed data.
- Verifying different bytes from those used to sign.
- Using cryptographic APIs without a key lifecycle plan.

## Key takeaways

- Select the primitive that matches the required security property.
- Protect keys and authenticate public-key identity.
- Reject invalid or altered data.

| Previous: [Chapter 117 - Sign Data with a Private Key](./117-sign-data-with-a-private-key.md) | [Course home](../README.md) | Next: [Chapter 119 - Work with Network Sockets](./119-use-network-sockets.md) |


## References

- [Verify API](https://nodejs.org/api/crypto.html#class-verify)

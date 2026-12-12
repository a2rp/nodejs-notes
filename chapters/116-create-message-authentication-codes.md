# Chapter 116 - Create Message Authentication Codes

| Previous: [Chapter 115 - Create Cryptographic Hashes](./115-create-cryptographic-hashes.md) | [Course home](../README.md) | Next: [Chapter 117 - Sign Data with a Private Key](./117-sign-data-with-a-private-key.md) |

**Section:** Crypto reference  
**Prerequisites:** Buffers and basic public/private key concepts  
**Core idea:** An HMAC combines a cryptographic hash with a secret key to authenticate data integrity.

## How it works

Keep the HMAC key secret and rotate it deliberately. Compare equal-length MACs with a timing-safe comparison. Include a version and unambiguous encoding for structured data; ambiguous serialization can cause different messages to share the same representation.

## Example

~~~js
const { createHmac, timingSafeEqual } = require("node:crypto");

function mac(key, message) {
  return createHmac("sha256", key).update(message).digest();
}

const expected = mac(secretKey, payload);
const received = Buffer.from(receivedHex, "hex");
const valid = received.length === expected.length &&
  timingSafeEqual(received, expected);
~~~

The example assumes key material or configuration has already been securely loaded. Never paste private keys or live secrets into source files, logs, or public responses.

## A second practical pattern

Version the message format, keep the exact bytes or canonical serialization stable, and define key rotation and revocation. Test valid, altered, malformed, expired, and unknown-key cases.

## Solved questions

1. **What security property does this provide?** An HMAC combines a cryptographic hash with a secret key to authenticate data integrity.
2. **What must remain private or trusted?** Secret keys must remain private; verification keys must be authenticated to the expected signer.
3. **What happens after a failed check?** Reject the data and do not perform the protected action.

## Exercises with solved answers

### Exercise 1

Why is a plain hash not enough to authenticate a message?

**Solution:** Anyone can compute the same hash. HMAC includes a secret key unavailable to an attacker.

### Exercise 2

Name one replay or key-management concern.

**Solution:** Use timestamps/nonces where appropriate, track key identifiers, and maintain rotation and revocation procedures.

## Coding challenge: Apply the primitive safely

Design a signed webhook verifier.

**Solved solution:** Compute HMAC over the exact raw request bytes, validate signature format and length, compare in constant time, reject stale timestamps, and prevent replay with an idempotency strategy.

## Common mistakes

- Confusing hashing, encryption, HMAC, and signatures.
- Trusting a public key supplied by the same untrusted source as the signed data.
- Verifying different bytes from those used to sign.
- Using cryptographic APIs without a key lifecycle plan.

## Key takeaways

- Select the primitive that matches the required security property.
- Protect keys and authenticate public-key identity.
- Reject invalid or altered data.

| Previous: [Chapter 115 - Create Cryptographic Hashes](./115-create-cryptographic-hashes.md) | [Course home](../README.md) | Next: [Chapter 117 - Sign Data with a Private Key](./117-sign-data-with-a-private-key.md) |


## References

- [HMAC API](https://nodejs.org/api/crypto.html#class-hmac)

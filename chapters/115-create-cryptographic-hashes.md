# Chapter 115 - Create Cryptographic Hashes

| Previous: [Chapter 114 - Use Elliptic-Curve Diffie-Hellman](./114-use-elliptic-curve-diffie-hellman.md) | [Course home](../README.md) | Next: [Chapter 116 - Create Message Authentication Codes](./116-create-message-authentication-codes.md) |

**Section:** Crypto reference  
**Prerequisites:** Buffers and basic public/private key concepts  
**Core idea:** A cryptographic hash maps input data to a fixed-size digest for integrity checks and fingerprints.

## How it works

A hash is not encryption and cannot be reversed to recover the input. An unkeyed hash does not prove who created a message. Do not store passwords with a fast general-purpose hash; use a dedicated password hashing algorithm with salts and suitable work factors.

## Example

~~~js
const { createHash } = require("node:crypto");

const digest = createHash("sha256")
  .update("report contents", "utf8")
  .digest("hex");

console.log(digest);
~~~

The example assumes key material or configuration has already been securely loaded. Never paste private keys or live secrets into source files, logs, or public responses.

## A second practical pattern

Version the message format, keep the exact bytes or canonical serialization stable, and define key rotation and revocation. Test valid, altered, malformed, expired, and unknown-key cases.

## Solved questions

1. **What security property does this provide?** A cryptographic hash maps input data to a fixed-size digest for integrity checks and fingerprints.
2. **What must remain private or trusted?** Secret keys must remain private; verification keys must be authenticated to the expected signer.
3. **What happens after a failed check?** Reject the data and do not perform the protected action.

## Exercises with solved answers

### Exercise 1

Can a SHA-256 digest be decrypted to the original message?

**Solution:** No. A cryptographic hash is one-way; it is not encryption.

### Exercise 2

Name one replay or key-management concern.

**Solution:** Use timestamps/nonces where appropriate, track key identifiers, and maintain rotation and revocation procedures.

## Coding challenge: Apply the primitive safely

Hash a file incrementally without loading the whole file into memory.

**Solved solution:** Pipe a file read stream into a createHash transform or update the hash for each chunk, then output the digest after the stream ends. Handle stream errors.

## Common mistakes

- Confusing hashing, encryption, HMAC, and signatures.
- Trusting a public key supplied by the same untrusted source as the signed data.
- Verifying different bytes from those used to sign.
- Using cryptographic APIs without a key lifecycle plan.

## Key takeaways

- Select the primitive that matches the required security property.
- Protect keys and authenticate public-key identity.
- Reject invalid or altered data.

| Previous: [Chapter 114 - Use Elliptic-Curve Diffie-Hellman](./114-use-elliptic-curve-diffie-hellman.md) | [Course home](../README.md) | Next: [Chapter 116 - Create Message Authentication Codes](./116-create-message-authentication-codes.md) |


## References

- [Hash API](https://nodejs.org/api/crypto.html#class-hash)

# Chapter 113 - Exchange Keys with Diffie-Hellman

| Previous: [Chapter 112 - Decrypt with Decipher APIs](./112-decrypt-with-decipher-apis.md) | [Course home](../README.md) | Next: [Chapter 114 - Use Elliptic-Curve Diffie-Hellman](./114-use-elliptic-curve-diffie-hellman.md) |

**Section:** Crypto reference  
**Prerequisites:** Buffers, key concepts, and secure secret handling  
**Core idea:** Diffie-Hellman lets two parties derive a shared secret over a public channel without sending the secret itself.

## How it works

A shared secret alone is not an authenticated session. An attacker can perform a man-in-the-middle exchange unless peers authenticate the handshake. Feed the shared secret into a key-derivation function with context; do not use it directly as an encryption key.

## Example

~~~js
const { createDiffieHellman } = require("node:crypto");

const alice = createDiffieHellman(2048);
const alicePublic = alice.generateKeys();

const bob = createDiffieHellman(alice.getPrime(), alice.getGenerator());
const bobPublic = bob.generateKeys();

const aSecret = alice.computeSecret(bobPublic);
const bSecret = bob.computeSecret(alicePublic);
console.log(aSecret.equals(bSecret));
~~~

Cryptographic primitives are easy to misuse. Use established protocols, protect keys, and never create your own algorithm or protocol for production without expert review.

## A second practical pattern

Store metadata needed for decryption alongside the ciphertext, but keep the key separate. Include a format version and key identifier so records can be migrated during rotation. Treat malformed or unauthenticated data as untrusted.

## Solved questions

1. **What does this primitive provide?** Diffie-Hellman lets two parties derive a shared secret over a public channel without sending the secret itself.
2. **What must remain protected?** Private keys and secret encryption keys.
3. **What should happen if verification or authentication fails?** Reject the data and avoid using partial output.

## Exercises with solved answers

### Exercise 1

Does Diffie-Hellman by itself authenticate a peer?

**Solution:** No. Add an authenticated protocol or verify signatures/certificates.

### Exercise 2

Name one protocol-level concern.

**Solution:** Peer authentication, nonce uniqueness, key derivation, versioning, or key rotation.

## Coding challenge: Design a safe crypto helper

Describe a secure key agreement flow for a client and service.

**Solved solution:** Use an authenticated ephemeral key exchange, verify peer identity, derive separate keys with HKDF and context labels, and rotate session keys according to the protocol.

## Common mistakes

- Reusing nonces with the same key.
- Treating key exchange as peer authentication.
- Using a raw shared secret directly as an application key.
- Returning partial plaintext after authentication failure.

## Key takeaways

- Know the exact security property provided by each primitive.
- Use unique nonces and authenticated encryption.
- Prefer established protocols and deliberate key management.

| Previous: [Chapter 112 - Decrypt with Decipher APIs](./112-decrypt-with-decipher-apis.md) | [Course home](../README.md) | Next: [Chapter 114 - Use Elliptic-Curve Diffie-Hellman](./114-use-elliptic-curve-diffie-hellman.md) |


## References

- [Diffie-Hellman API](https://nodejs.org/api/crypto.html#class-diffiehellman)

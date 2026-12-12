# Chapter 114 - Use Elliptic-Curve Diffie-Hellman

| Previous: [Chapter 113 - Exchange Keys with Diffie-Hellman](./113-exchange-keys-with-diffie-hellman.md) | [Course home](../README.md) | Next: [Chapter 115 - Create Cryptographic Hashes](./115-create-cryptographic-hashes.md) |

**Section:** Crypto reference  
**Prerequisites:** Buffers, key concepts, and secure secret handling  
**Core idea:** ECDH derives a shared secret using elliptic-curve key pairs with compact public keys.

## How it works

Both parties derive the same secret without transmitting it. The public keys still need authentication, and the secret should be passed through HKDF to derive purpose-specific keys. Prefer established, reviewed protocols over assembling primitives by hand.

## Example

~~~js
const { generateKeyPairSync, diffieHellman } = require("node:crypto");

const alice = generateKeyPairSync("ec", { namedCurve: "prime256v1" });
const bob = generateKeyPairSync("ec", { namedCurve: "prime256v1" });

const aSecret = diffieHellman({
  privateKey: alice.privateKey,
  publicKey: bob.publicKey
});
const bSecret = diffieHellman({
  privateKey: bob.privateKey,
  publicKey: alice.publicKey
});
console.log(aSecret.equals(bSecret));
~~~

Cryptographic primitives are easy to misuse. Use established protocols, protect keys, and never create your own algorithm or protocol for production without expert review.

## A second practical pattern

Store metadata needed for decryption alongside the ciphertext, but keep the key separate. Include a format version and key identifier so records can be migrated during rotation. Treat malformed or unauthenticated data as untrusted.

## Solved questions

1. **What does this primitive provide?** ECDH derives a shared secret using elliptic-curve key pairs with compact public keys.
2. **What must remain protected?** Private keys and secret encryption keys.
3. **What should happen if verification or authentication fails?** Reject the data and avoid using partial output.

## Exercises with solved answers

### Exercise 1

What should be done with the raw ECDH secret?

**Solution:** Use a key-derivation function such as HKDF with explicit context to derive keys; do not use it directly.

### Exercise 2

Name one protocol-level concern.

**Solution:** Peer authentication, nonce uniqueness, key derivation, versioning, or key rotation.

## Coding challenge: Design a safe crypto helper

Design a versioned ECDH handshake record.

**Solved solution:** Include protocol version, public key, and authenticated identity data. Verify the peer, derive shared secret, run HKDF with context and direction labels, and reject malformed or downgraded handshakes.

## Common mistakes

- Reusing nonces with the same key.
- Treating key exchange as peer authentication.
- Using a raw shared secret directly as an application key.
- Returning partial plaintext after authentication failure.

## Key takeaways

- Know the exact security property provided by each primitive.
- Use unique nonces and authenticated encryption.
- Prefer established protocols and deliberate key management.

| Previous: [Chapter 113 - Exchange Keys with Diffie-Hellman](./113-exchange-keys-with-diffie-hellman.md) | [Course home](../README.md) | Next: [Chapter 115 - Create Cryptographic Hashes](./115-create-cryptographic-hashes.md) |


## References

- [ECDH API](https://nodejs.org/api/crypto.html#class-ecdh)

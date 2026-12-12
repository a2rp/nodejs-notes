# Chapter 111 - Encrypt with Cipher APIs

| Previous: [Chapter 110 - Use Worker Threads Correctly](./110-use-worker-threads-correctly.md) | [Course home](../README.md) | Next: [Chapter 112 - Decrypt with Decipher APIs](./112-decrypt-with-decipher-apis.md) |

**Section:** Crypto reference  
**Prerequisites:** Buffers, key concepts, and secure secret handling  
**Core idea:** Cipher APIs encrypt data with a selected algorithm, key, and nonce or initialization vector.

## How it works

Authenticated encryption such as AES-GCM provides confidentiality and tamper detection. Keep keys in a secret manager, generate a unique nonce for every encryption with a given key, and store the nonce and authentication tag with ciphertext. Do not invent algorithms or reuse a nonce.

## Example

~~~js
const { createCipheriv, randomBytes } = require("node:crypto");

const key = randomBytes(32);
const iv = randomBytes(12);
const cipher = createCipheriv("aes-256-gcm", key, iv);

const encrypted = Buffer.concat([
  cipher.update("private message", "utf8"),
  cipher.final()
]);
const tag = cipher.getAuthTag();
~~~

Cryptographic primitives are easy to misuse. Use established protocols, protect keys, and never create your own algorithm or protocol for production without expert review.

## A second practical pattern

Store metadata needed for decryption alongside the ciphertext, but keep the key separate. Include a format version and key identifier so records can be migrated during rotation. Treat malformed or unauthenticated data as untrusted.

## Solved questions

1. **What does this primitive provide?** Cipher APIs encrypt data with a selected algorithm, key, and nonce or initialization vector.
2. **What must remain protected?** Private keys and secret encryption keys.
3. **What should happen if verification or authentication fails?** Reject the data and avoid using partial output.

## Exercises with solved answers

### Exercise 1

Why must an AES-GCM nonce not be reused with the same key?

**Solution:** Nonce reuse can break confidentiality and authentication guarantees.

### Exercise 2

Name one protocol-level concern.

**Solution:** Peer authentication, nonce uniqueness, key derivation, versioning, or key rotation.

## Coding challenge: Design a safe crypto helper

Design an encrypted record format.

**Solved solution:** Store algorithm/version, nonce, authentication tag, and ciphertext. Keep the key outside the record, use a unique nonce, and plan key rotation and authenticated decryption failure handling.

## Common mistakes

- Reusing nonces with the same key.
- Treating key exchange as peer authentication.
- Using a raw shared secret directly as an application key.
- Returning partial plaintext after authentication failure.

## Key takeaways

- Know the exact security property provided by each primitive.
- Use unique nonces and authenticated encryption.
- Prefer established protocols and deliberate key management.

| Previous: [Chapter 110 - Use Worker Threads Correctly](./110-use-worker-threads-correctly.md) | [Course home](../README.md) | Next: [Chapter 112 - Decrypt with Decipher APIs](./112-decrypt-with-decipher-apis.md) |


## References

- [Cipher API](https://nodejs.org/api/crypto.html#class-cipher)

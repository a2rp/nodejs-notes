# Chapter 112 - Decrypt with Decipher APIs

| Previous: [Chapter 111 - Encrypt with Cipher APIs](./111-encrypt-with-cipher-apis.md) | [Course home](../README.md) | Next: [Chapter 113 - Exchange Keys with Diffie-Hellman](./113-exchange-keys-with-diffie-hellman.md) |

**Section:** Crypto reference  
**Prerequisites:** Buffers, key concepts, and secure secret handling  
**Core idea:** Decipher APIs recover plaintext and verify authentication data when using an authenticated cipher.

## How it works

With authenticated encryption, final can throw if the ciphertext, key, nonce, or tag is wrong. Treat that as a single authentication failure. Do not release partial plaintext before authentication succeeds. Keep key handling and error messages private.

## Example

~~~js
const { createDecipheriv } = require("node:crypto");

function decrypt(ciphertext, key, iv, tag) {
  const decipher = createDecipheriv("aes-256-gcm", key, iv);
  decipher.setAuthTag(tag);
  return Buffer.concat([
    decipher.update(ciphertext),
    decipher.final()
  ]);
}
~~~

Cryptographic primitives are easy to misuse. Use established protocols, protect keys, and never create your own algorithm or protocol for production without expert review.

## A second practical pattern

Store metadata needed for decryption alongside the ciphertext, but keep the key separate. Include a format version and key identifier so records can be migrated during rotation. Treat malformed or unauthenticated data as untrusted.

## Solved questions

1. **What does this primitive provide?** Decipher APIs recover plaintext and verify authentication data when using an authenticated cipher.
2. **What must remain protected?** Private keys and secret encryption keys.
3. **What should happen if verification or authentication fails?** Reject the data and avoid using partial output.

## Exercises with solved answers

### Exercise 1

What should happen when authentication fails?

**Solution:** Reject the record and do not use or reveal any plaintext.

### Exercise 2

Name one protocol-level concern.

**Solution:** Peer authentication, nonce uniqueness, key derivation, versioning, or key rotation.

## Coding challenge: Design a safe crypto helper

Add a safe decrypt wrapper that returns either plaintext or a generic failure.

**Solved solution:** Wrap decipher operations in try/catch, return a result type with plaintext only after final succeeds, and report one generic invalid-record error without leaking internal details.

## Common mistakes

- Reusing nonces with the same key.
- Treating key exchange as peer authentication.
- Using a raw shared secret directly as an application key.
- Returning partial plaintext after authentication failure.

## Key takeaways

- Know the exact security property provided by each primitive.
- Use unique nonces and authenticated encryption.
- Prefer established protocols and deliberate key management.

| Previous: [Chapter 111 - Encrypt with Cipher APIs](./111-encrypt-with-cipher-apis.md) | [Course home](../README.md) | Next: [Chapter 113 - Exchange Keys with Diffie-Hellman](./113-exchange-keys-with-diffie-hellman.md) |


## References

- [Decipher API](https://nodejs.org/api/crypto.html#class-decipher)

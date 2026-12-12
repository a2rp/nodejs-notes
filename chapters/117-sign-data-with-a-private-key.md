# Chapter 117 - Sign Data with a Private Key

| Previous: [Chapter 116 - Create Message Authentication Codes](./116-create-message-authentication-codes.md) | [Course home](../README.md) | Next: [Chapter 118 - Verify Signed Data](./118-verify-signed-data.md) |

**Section:** Crypto reference  
**Prerequisites:** Buffers and basic public/private key concepts  
**Core idea:** A digital signature uses a private key to authenticate data and can be checked with the matching public key.

## How it works

Keep the private signing key protected and separate from public verification keys. A signature proves the data matches a key, not that the key belongs to a trusted person; distribute and validate public keys through a trusted process. Sign a canonical byte representation.

## Example

~~~js
const { sign } = require("node:crypto");

const signature = sign(
  "sha256",
  Buffer.from("release manifest"),
  privateKey
);
console.log(signature.toString("base64"));
~~~

The example assumes key material or configuration has already been securely loaded. Never paste private keys or live secrets into source files, logs, or public responses.

## A second practical pattern

Version the message format, keep the exact bytes or canonical serialization stable, and define key rotation and revocation. Test valid, altered, malformed, expired, and unknown-key cases.

## Solved questions

1. **What security property does this provide?** A digital signature uses a private key to authenticate data and can be checked with the matching public key.
2. **What must remain private or trusted?** Secret keys must remain private; verification keys must be authenticated to the expected signer.
3. **What happens after a failed check?** Reject the data and do not perform the protected action.

## Exercises with solved answers

### Exercise 1

Should the private signing key be sent with the signature?

**Solution:** No. The signature is shared, but the private key must remain protected.

### Exercise 2

Name one replay or key-management concern.

**Solution:** Use timestamps/nonces where appropriate, track key identifiers, and maintain rotation and revocation procedures.

## Coding challenge: Apply the primitive safely

Create a release-signing procedure.

**Solved solution:** Canonicalize the manifest, sign it with a protected private key, publish the signature and key identifier, verify using a trusted public key, and rotate/revoke keys with an auditable process.

## Common mistakes

- Confusing hashing, encryption, HMAC, and signatures.
- Trusting a public key supplied by the same untrusted source as the signed data.
- Verifying different bytes from those used to sign.
- Using cryptographic APIs without a key lifecycle plan.

## Key takeaways

- Select the primitive that matches the required security property.
- Protect keys and authenticate public-key identity.
- Reject invalid or altered data.

| Previous: [Chapter 116 - Create Message Authentication Codes](./116-create-message-authentication-codes.md) | [Course home](../README.md) | Next: [Chapter 118 - Verify Signed Data](./118-verify-signed-data.md) |


## References

- [Sign API](https://nodejs.org/api/crypto.html#class-sign)

# 4. Cryptographic API Key Management

## Purpose
API keys authenticate machine-to-machine clients accessing protected endpoints.

## Key generation
The implementation uses Node.js `crypto.randomBytes(32)` to create 256 bits of cryptographically secure random material. The visible format begins with `wf_live_`.

## Storage
The raw key is returned only at creation time. MongoDB stores:
- tenant ID
- a short non-secret prefix used to locate the record
- HMAC-SHA256 digest
- label, status, expiration and timestamps

The server computes HMAC-SHA256 with a secret pepper held outside the database. The pepper must be kept in a secret manager or protected environment configuration and must not be committed to source control.

## Verification
1. Read the `x-api-key` header.
2. Validate basic input length.
3. Find the active record by its prefix.
4. Reject expired keys.
5. Recompute the HMAC digest.
6. Compare digests with `crypto.timingSafeEqual`.
7. Resolve the tenant and check that it is active.

## Revocation and expiration
An administrator can revoke a key. Revoked keys are excluded from verification. Optional expiration timestamps are checked on every authentication request.

## Operational requirements
Never log or store raw keys. Display a new key once, ask the client to store it securely, and provide a rotation process that creates a replacement key before revoking the old one.

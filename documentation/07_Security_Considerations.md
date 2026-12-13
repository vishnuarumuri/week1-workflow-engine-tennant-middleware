# 7. Security Considerations

1. Use HTTPS for all non-local traffic.
2. Generate API keys using a cryptographically secure random generator.
3. Store only HMAC digests; never persist raw API keys.
4. Keep `API_KEY_PEPPER` and `ADMIN_TOKEN` out of source control.
5. Use a dedicated secret manager in production.
6. Compare secret values using timing-safe comparisons.
7. Never trust client-supplied tenant IDs.
8. Scope all tenant-owned database queries by authenticated tenant ID.
9. Revoke compromised keys promptly and support rotation.
10. Avoid logging authorization headers, API keys, or secrets.
11. Protect administrative endpoints with a proper administrator identity and role-based authorization in production. The sample shared admin token is for local bootstrap/demo use only.
12. Use least-privilege MongoDB and Redis accounts, private networking, backups, monitoring, and security updates.
13. Set request body size limits and validate all input.
14. Review rate-limit behavior during Redis outages and under multi-instance load.

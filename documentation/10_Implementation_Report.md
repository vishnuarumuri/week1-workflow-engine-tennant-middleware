# 10. Implementation Report

## Project module
Week 1 – Task 3: Express middleware for tenant context routing, rate-limiting, and cryptographic API key management.

## Implemented in this starter package
- Express application and server bootstrap
- MongoDB Tenant and ApiKey models
- Cryptographically random API key generation
- HMAC-SHA256 digest storage and timing-safe verification
- Key expiration and revocation
- Tenant authentication and context middleware
- Redis-backed per-tenant rate limiting
- Admin-protected tenant and API key management routes
- Health endpoint
- Postman collection and technical documentation

## Work to verify locally
Install dependencies, configure secrets, start MongoDB and Redis, run the server, and execute every test case. Add actual results and screenshots before submitting.

## Known limitations
- Shared admin token is a bootstrap example, not a full admin identity system.
- No audit-log pipeline or key rotation workflow is included.
- No complete workflow/DAG/Saga APIs are included.
- Automated integration tests require a running test MongoDB and Redis environment.
- Production deployment, monitoring, secret management, backups, and load testing remain deployment tasks.

## Future enhancements
Administrator identity and RBAC, API key rotation, audit logs, tenant-specific subscription quotas, metrics and alerting, automated integration tests, and deployment pipelines.

# Multi-Tenant Distributed Workflow & Saga Orchestration Engine
## Week 1 – Task 3: Express Middleware

This repository implements the assigned backend foundation:

- Cryptographic API key generation, verification, expiration, and revocation
- Tenant authentication and trusted tenant context
- Tenant-specific rate limiting using Redis
- MongoDB models for tenants and API keys
- Admin-protected API key management endpoints
- Health endpoint, Postman collection, and technical documentation

> Scope: this is the Week 1, Task 3 module. It does not implement the React DAG canvas or the complete Saga/workflow execution engine.

## Requirements

- Node.js 20+
- MongoDB 6+
- Redis 7+
- Postman (optional, for manual API testing)

## Quick start

1. Copy `.env.example` to `.env` and set strong secrets.
2. Install dependencies:

   ```bash
   npm install
   ```

3. Start MongoDB and Redis. You can use the supplied Docker Compose file:

   ```bash
   docker compose up -d
   ```

4. Start the API:

   ```bash
   npm run dev
   ```

5. Check health:

   ```bash
   curl http://localhost:5000/health
   ```

## Configure secrets

Generate strong values instead of using the examples:

```bash
node -e "console.log(require('crypto').randomBytes(48).toString('hex'))"
```

Use separate random values for `API_KEY_PEPPER` and `ADMIN_TOKEN`. Never commit `.env`.

## Create a tenant and its first API key

The first tenant/key creation is an administrative operation protected by `x-admin-token`.

```bash
curl -X POST http://localhost:5000/api/admin/tenants \
  -H "Content-Type: application/json" \
  -H "x-admin-token: YOUR_ADMIN_TOKEN" \
  -d '{"name":"ABC Technologies"}'
```

The response contains the new `tenantId`. Create a key:

```bash
curl -X POST http://localhost:5000/api/admin/tenants/TENANT_ID/keys \
  -H "Content-Type: application/json" \
  -H "x-admin-token: YOUR_ADMIN_TOKEN" \
  -d '{"label":"Development key","expiresInDays":90}'
```

Copy the returned `apiKey` immediately. It is displayed only once; the database stores only its HMAC digest.

## Call a protected endpoint

```bash
curl http://localhost:5000/api/tenant/profile \
  -H "x-api-key: YOUR_API_KEY"
```

## Useful commands

```bash
npm run dev       # development server
npm start         # production-style server
npm test          # automated tests
```

## Middleware order

`authenticateTenant` → `tenantContext` → `rateLimiter` → controller.

Every tenant-owned database query must include the authenticated tenant ID, for example:

```js
Workflow.find({ tenantId: req.tenant.id });
```

Never trust a tenant ID supplied by the client as proof of identity.

## Important production notes

This is a starter implementation and requires deployment-specific hardening before production use. Use HTTPS, a managed secret store, restricted MongoDB/Redis network access, backups, monitoring, audit logs, key rotation procedures, and a reviewed admin identity system. The example `x-admin-token` is a simple bootstrap/admin protection mechanism, not a substitute for a full administrator identity and role-based access-control system. Configure rate-limit policy and Redis outage behavior to match your service-level requirements.

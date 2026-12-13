# 2. System Architecture

## Components
- Client application: sends requests and an `x-api-key` header.
- Express API: receives requests and runs middleware in order.
- API key service: finds a key by its non-secret prefix and verifies its HMAC digest.
- MongoDB: stores tenant and API key metadata.
- Tenant context middleware: attaches authenticated tenant identity to `req.tenant` and `req.tenantId`.
- Redis: stores shared rate-limit counters.
- Controller: performs tenant-scoped application operations.

## Request lifecycle
1. Client sends an HTTP request with `x-api-key`.
2. Authentication middleware validates the key and retrieves its tenant.
3. The tenant's status is checked.
4. Tenant context middleware exposes the verified tenant identity to downstream code.
5. Rate limiter consumes a Redis-backed point for that tenant.
6. The controller handles the request.
7. Express returns a response.

## Middleware order
`authenticateTenant` → `tenantContext` → `rateLimiter` → controller.

Authentication must precede tenant-specific limiting because the trusted tenant identifier is not known until the key is verified.

## Data stores
MongoDB stores tenant records and API key metadata. Redis stores ephemeral request counters shared by all API server instances.

## Architecture diagram (text)
Client → Express → API key authentication → tenant context → Redis rate limiter → tenant controller → response.

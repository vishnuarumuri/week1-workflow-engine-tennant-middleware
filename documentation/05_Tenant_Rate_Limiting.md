# 5. Tenant-Based Rate Limiting

## Purpose
Rate limiting controls how many requests a tenant can make during a configured time period. It helps protect availability and manage shared capacity.

## Strategy
The rate-limit key is the authenticated tenant ID, not only the client IP address. Each tenant therefore has an independent counter.

## Starter configuration
- Default allowance: 100 points
- Time window: 60 seconds
- Counter store: Redis
- Exceeded response: HTTP 429

The values are configurable through `RATE_LIMIT_POINTS` and `RATE_LIMIT_DURATION`.

## Why Redis?
An in-memory counter is local to one Node.js process. In a multi-instance deployment, separate processes would have inconsistent counters. Redis provides a shared counter store and fast operations.

## Response
When the quota is exceeded, the API returns 429 and a `Retry-After` header, together with a JSON error body.

## Production considerations
Define a deliberate policy for Redis outages, configure connection timeouts and monitoring, and test behavior across multiple application instances. The starter implementation fails requests through the error handler if Redis cannot enforce the limit; confirm this fail-closed behavior is appropriate for the service.

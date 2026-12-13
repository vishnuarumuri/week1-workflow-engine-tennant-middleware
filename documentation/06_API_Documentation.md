# 6. API Documentation

Base URL: `http://localhost:5000`

## Health
`GET /health`

Returns MongoDB and Redis availability. Expected status: 200 when both are reachable; 503 otherwise.

## Create tenant (admin)
`POST /api/admin/tenants`

Header: `x-admin-token: <ADMIN_TOKEN>`

Body:
```json
{ "name": "ABC Technologies" }
```

Returns 201 and a tenant ID.

## Create API key (admin)
`POST /api/admin/tenants/:tenantId/keys`

Headers: `x-admin-token: <ADMIN_TOKEN>`, `Content-Type: application/json`

Body:
```json
{ "label": "Production integration", "expiresInDays": 90 }
```

`expiresInDays` is optional; if supplied, it must be an integer from 1 to 3650. The raw API key is returned once.

## List API keys (admin)
`GET /api/admin/tenants/:tenantId/keys`

Returns metadata only. It never returns the raw key or digest.

## Revoke API key (admin)
`DELETE /api/admin/tenants/:tenantId/keys/:keyId`

Revokes an active key belonging to that tenant.

## Tenant profile (tenant API)
`GET /api/tenant/profile`

Header: `x-api-key: <API_KEY>`

Returns the authenticated tenant profile and the non-secret key prefix.

## Common status codes
- 200: successful request
- 201: resource created
- 400: validation error
- 401: missing or invalid credentials
- 403: tenant suspended or access forbidden
- 404: endpoint/resource not found
- 429: tenant rate limit exceeded
- 500: unexpected server error
- 503: health check reports dependency unavailable

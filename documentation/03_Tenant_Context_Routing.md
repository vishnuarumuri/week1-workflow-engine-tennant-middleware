# 3. Tenant Context Routing

## Definition
Tenant context routing identifies the organization associated with an authenticated request and makes that identity available to downstream middleware and controllers.

## Trusted identity
The tenant ID is derived from the verified API key database record. A tenant ID supplied by the client must never be treated as proof of identity.

## Request context
After authentication:
- `req.tenant.id`: verified tenant identifier.
- `req.tenant.name`: tenant display name.
- `req.tenantId`: convenience property for tenant-scoped operations.
- `req.authenticatedApiKey`: identifier and prefix of the key used.

## Tenant isolation rule
Every query for tenant-owned data must include the authenticated tenant ID. Example:

```js
const workflows = await Workflow.find({ tenantId: req.tenant.id });
```

Do not fetch a resource by its ID alone if it belongs to a tenant. Scope it:

```js
const workflow = await Workflow.findOne({
  _id: req.params.workflowId,
  tenantId: req.tenant.id
});
```

## Example
ABC Technologies and XYZ Solutions use the same API. ABC's key resolves to ABC's tenant record; XYZ's key resolves to XYZ's tenant record. Each request is processed under its authenticated tenant context.

## Failure handling
Missing, invalid, expired, or revoked credentials return 401. A suspended or unavailable tenant returns 403.

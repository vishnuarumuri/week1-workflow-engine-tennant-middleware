# Architecture diagrams

The diagrams can be rendered from the Mermaid source below in any Mermaid-compatible Markdown viewer.

## Request lifecycle

```mermaid
flowchart TD
  A[Client request with x-api-key] --> B[Express API]
  B --> C[Authenticate API key]
  C --> D{Key valid and tenant active?}
  D -- No --> E[401 or 403 response]
  D -- Yes --> F[Attach trusted tenant context]
  F --> G[Redis tenant rate limiter]
  G --> H{Within quota?}
  H -- No --> I[429 response]
  H -- Yes --> J[Tenant-scoped controller]
  J --> K[HTTP response]
```

## API key lifecycle

```mermaid
flowchart TD
  A[Admin requests key] --> B[Generate secure random key]
  B --> C[Calculate HMAC digest]
  C --> D[Store prefix and digest]
  D --> E[Show raw key once]
  E --> F[Client sends key]
  F --> G[Find record by prefix]
  G --> H[Recalculate and timing-safe compare digest]
  H --> I{Valid, active, not expired?}
  I -- Yes --> J[Authenticate tenant]
  I -- No --> K[Reject request]
```

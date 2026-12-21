---
name: encore-go-api
description: "Expose Go framework routes through a Cloud SDK gateway or investigate a 404."
---

# Route requests to a Go service

1. Register the route with the service's own framework. For a Go ServeMux, use `mux.HandleFunc("GET /orders/{id}", getOrder)` and `r.PathValue("id")`. Validate the input and authorize access in the handler or middleware.
2. Keep the full service path, including the prefix. For a service serving only `/orders` and its children, the following `api` object in `encore.service.json` exposes the individual order path on a declared `api` gateway.

```json
{
  "api": {
    "specs": [{ "type": "http", "prefix": "/orders" }],
    "expose": [{ "gateway": "api", "path": "/orders/{id}" }]
  }
}
```

3. Check every HTTP method on that path. The gateway forwards all methods that match. Keep internal operations on unexposed paths. To publish a whole subtree, review both `/orders` and `/orders/{*rest}` separately.
4. Use `encore check 'curl /orders/1 -i'` with known local data and the default gateway. If a route only works via the direct service URL, inspect the routing rules in `encore debug meta --format json`. A plain `http` spec supports passthrough. Use an existing OpenAPI spec when typed clients are needed.

[Cloud SDK reference](https://github.com/encoredev/skills/tree/main/skills/encore-api)

---
name: encore-go-service
description: "Configure an existing Go server with the Encore Cloud SDK and an HTTP gateway."
---

# Connect a Go service

In a project without an Encore manifest, run `encore app init` once at the repository root. In the server directory, run `go get sdk.encore.dev/v2`. SDK v2.0.6 requires Go 1.27.4 or newer. Services can be siblings. Keep each service outside other service directories.

For a service named `orders`, add `encore.service.json` beside `main.go`.

```json
{
  "name": "orders",
  "lang": "go",
  "api": {
    "specs": [{ "type": "http", "name": "orders", "prefix": "/" }],
    "expose": [{ "gateway": "api", "path": "/health" }]
  }
}
```

Reuse the `api` gateway if it exists. Otherwise create `encore.gateway.json` containing `{"name": "api"}` beside `encore.service.json`. For multiple services in separate directories, place `gateway/encore.gateway.json` in a sibling directory, alongside `orders/`. A gateway and a service may share one directory. Nesting either directory inside the other causes `ENC0020`. This example exposes only `/health`. Omit `expose` and the gateway for a private service.

Pass the existing `http.Handler` to `encore.Run` from `sdk.encore.dev/v2` in `main` and handle startup errors. The default build target is the service directory. Set `package` for a different main package.

```go
package main

import (
	"log"
	"net/http"

	encore "sdk.encore.dev/v2"
)

func main() {
	mux := http.NewServeMux()
	mux.HandleFunc("GET /health", func(w http.ResponseWriter, r *http.Request) {
		w.WriteHeader(http.StatusNoContent)
	})
	if err := encore.Run(mux); err != nil {
		log.Fatal(err)
	}
}
```

Run `encore run` and check for HTTP 204 with `curl -i http://api.localhost:4000/health`. Substitute the actual port. For the private variant use `http://orders.localhost:4000/health`. Preserve the project's existing dependencies and verify its tests with `encore test`.

[Cloud SDK reference](https://github.com/encoredev/skills/tree/main/skills/encore-service)

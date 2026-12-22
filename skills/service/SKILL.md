---
name: encore-service
description: "Configure an existing TypeScript server with the Encore Cloud SDK and an HTTP gateway."
---

# Connect a TypeScript service

In a project without an Encore manifest, run `encore app init` once at the repository root. In the server directory, run `npm install @encore.dev/sdk` or the equivalent for its package manager. Services can be siblings. Keep each service outside other service directories.

For a service named `orders`, add `encore.service.json` beside `server.ts`.

```json
{
  "name": "orders",
  "lang": "typescript",
  "entry": "server.ts",
  "api": {
    "specs": [{ "type": "http", "name": "orders", "prefix": "/" }],
    "expose": [{ "gateway": "api", "path": "/health" }]
  }
}
```

Reuse the `api` gateway if it exists. Otherwise create `encore.gateway.json` containing `{"name": "api"}` beside `encore.service.json`. For multiple services in separate directories, place `gateway/encore.gateway.json` in a sibling directory, alongside `orders/`. A gateway and a service may share one directory. Nesting either directory inside the other causes `ENC0020`. This example exposes only `/health`. Omit `expose` and the gateway for a private service.

For Express, replace `app.listen(...)` with `await run(app)` from `@encore.dev/sdk` after registering middleware and routes. The example uses Express with ES modules and a Node version that strips TypeScript types by default (22.18+). If the project already has a dev script, use the manifest’s `dev.script` setting to run it.

```ts
import express from "express";
import { run } from "@encore.dev/sdk";

const app = express();
app.get("/health", (_req, res) => {
  res.sendStatus(204);
});
await run(app);
```

Run `encore run` and check for HTTP 204 with `curl -i http://api.localhost:4000/health`. Substitute the actual port. For the private variant use `http://orders.localhost:4000/health`. Preserve the project's existing dependencies and verify its tests with `encore test`.

[Cloud SDK reference](https://github.com/encoredev/skills/tree/main/skills/encore-service)

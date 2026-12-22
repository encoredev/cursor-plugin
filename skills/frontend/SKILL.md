---
name: encore-frontend
description: "Connect a static frontend or a server-rendered app to an Encore Cloud SDK gateway."
---

# Call an API from a frontend

Identify the gateway that exposes the intended route. Keep browser requests on that gateway so CORS and authentication rules apply.

For a static TypeScript app with a dev script and a build that writes `dist`, add `web/encore.frontend.json` next to its package file.

```json
{
  "name": "web",
  "lang": "typescript",
  "gateways": ["api"]
}
```

For a server-rendered Next.js app, put `"frontend": {"gateways": ["api"]}` in the web service's `encore.service.json`. Listing the gateway allows the frontend's origins with credentials. Keep secret values server-side.

- For an HTTP passthrough route in Vite, call `fetch(new URL("/health", import.meta.env.VITE_ENCORE_GATEWAY_URL_API))`. Next.js uses `process.env.NEXT_PUBLIC_ENCORE_GATEWAY_URL_API`. Validate the URL before use.
- For typed specs, install `@encore.dev/frontend` matching the CLI version, run `encore gen clients` and inspect `encore_gen/gateway/api.ts`. Supply the gateway URL as `baseURL` when constructing the client.
- Run `encore run`, open the printed frontend URL and inspect a request in `encore dashboard`. Use the MCP `cors_check` tool with the actual origin, path and method to diagnose browser failures.

[Cloud SDK reference](https://github.com/encoredev/skills/tree/main/skills/encore-frontend)

---
description: "Use the Encore Cloud SDK with TypeScript services, HTTP routes, infrastructure and tests."
---

# TypeScript services with the Encore Cloud SDK

- Check for `encore.app.json` and read the project's own instructions. In a project without an Encore manifest, start with a template or initialize the existing repository as appropriate.
- Use one `encore.service.json` per service. Keep the project's router, middleware and build tooling. For Express, replace `app.listen(...)` with `await run(app)` from `@encore.dev/sdk` after registering middleware and routes.
- Match `api.specs` to what the service handles. A gateway must exist before `api.expose` can route a public path. Preserve private routes and authorization checks.
- Declare SDK resources at module scope with literal names. Preserve external connections when the project already manages those resources. Keep secret values out of the repository.
- Keep the configured runner and load the matching `@encore.dev/sdk/testing` adapter for isolation. Ensure the manifest points to the actual startup file or script.
- Run `encore test` and verify the intended gateway URL or internal service URL. Check local traces with `encore dashboard`. Leave generated clients to `encore gen clients`.

[Framework integration](https://encore.dev/docs/frameworks) · [TypeScript examples](https://github.com/encoredev/skills/blob/main/skills/encore-service/references/typescript.md)

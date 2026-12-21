---
description: "Use the Encore Cloud SDK with Go services, HTTP routes, infrastructure and tests."
---

# Go services with the Encore Cloud SDK

- Check for `encore.app.json` and read the project's own instructions. In a project without an Encore manifest, start with a template or initialize the existing repository as appropriate.
- Use one `encore.service.json` per service. Keep the project's router, middleware and build tooling. Pass the existing `http.Handler` to `encore.Run` from `sdk.encore.dev/v2` in `main` and handle startup errors.
- Match `api.specs` to what the service handles. A gateway must exist before `api.expose` can route a public path. Preserve private routes and authorization checks.
- Declare SDK resources at package scope with literal names. Preserve external connections when the project already manages those resources. Keep secret values out of the repository.
- Pass the request context through database and service calls. Use `encoretest.Begin(t)` for test isolation.
- Run `encore test` and verify the intended gateway URL or internal service URL. Check local traces with `encore dashboard`. Leave generated clients to `encore gen clients`.

[Framework integration](https://encore.dev/docs/frameworks) · [Go examples](https://github.com/encoredev/skills/blob/main/skills/encore-service/references/go.md)

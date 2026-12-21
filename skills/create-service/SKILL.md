---
name: create-service
description: "Scaffold a Cloud SDK service inside an app and verify its private and public routes."
---

# Create a service

With no project yet, use `encore-getting-started` or `encore-go-getting-started` for a complete example. If the task is to bring an existing server under Encore, use `encore-migrate`.

1. From the app root, check `encore service list` and the gateway and frontend names. Pick a unique lowercase name. Keep the new directory outside other services.
2. Run `encore service new billing` to choose a template interactively. In an agent session use the MCP `service_templates` tool to select an ID and run `encore service new billing --template <id> --ui plain`.
3. Inspect the generated `encore.service.json` and startup file. Keep the template's framework unless the project calls for a different one. Add only the requested resources.
4. Under `encore run`, check a generated route at `http://localhost:4000/billing/<route>` using the printed port. Add `api.expose` rules for intended public paths on a declared gateway. Test gateway access separately.
5. Run `encore test --services billing` when the service has tests. Report the routes, reachability and any required configuration.

[Cloud SDK reference](https://github.com/encoredev/skills/tree/main/skills/encore-service)

---
name: encore-getting-started
description: "Create a TypeScript app with the Encore Cloud SDK and verify it locally."
---

# Start a TypeScript app

Install the [Encore CLI](https://encore.dev/docs/installation) and [Bun](https://bun.sh/docs/installation). The `hello-world-typescript` template uses Bun. For an existing Node.js server, keep Node.js and follow `encore-service` instead. From the parent directory for a new project, run

```sh
encore app new demo --template hello-world-typescript
cd demo
encore run
```

Open a second terminal and run `curl http://api.localhost:4000/hello/World`. Use the port printed by the CLI. From the app directory, inspect the trace with `encore dashboard`. The template supplies a service and gateway, so you can edit the handler and repeat the request.

For an existing backend, initialize it in place with `encore app init` if it has no Encore manifest. Follow `encore-service` to connect `@encore.dev/sdk` to its server. Leave current infrastructure in place while verifying the integration.

Local development works without a cloud account. Use `deploy` when the developer wants to connect AWS or Google Cloud.

[Cloud SDK reference](https://github.com/encoredev/skills/tree/main/skills/encore-getting-started)

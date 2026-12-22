# Encore Plugin for Cursor

Use the [Encore Cloud SDK](https://encore.dev/docs) in Cursor to run a backend and its infrastructure locally. Start with a working example or add the SDK to a TypeScript or Go service. Keep your router, middleware and the infrastructure you already operate.

## Set up Cursor

1. [Install the Encore CLI](https://encore.dev/docs/installation) and check that `encore` is on Cursor's PATH.
2. Install the Encore plugin from Cursor Marketplace. In Cursor's MCP settings, check that `encore-mcp` is enabled. Keep one Encore server across your plugin, user and workspace settings.
3. Open the app folder in Cursor. Ask the agent to list the services and the routes each gateway exposes.

The plugin starts [Encore MCP](https://encore.dev/docs/mcp) with `encore mcp`. A single server handles all workspaces. Local tools take an absolute app path and can start the components they need. To grant the agent access to deployed environments, run `encore mcp login` separately and select the apps and permissions.

## Start from scratch

The [TypeScript starter](https://github.com/encoredev/examples/tree/cloud-sdk/apps/hello-world-typescript) uses [Bun](https://bun.sh/docs/installation). If you already have a Node.js server, skip to the existing project instructions and keep Node.js.

```sh
encore app new demo --template hello-world-typescript
cd demo
encore run
```

For Go, choose `hello-world-go`. In a second terminal, call the template's gateway with `curl http://api.localhost:4000/hello/World`. Use the port printed by the CLI if it differs. Run `encore dashboard` in the app folder to inspect the request.

## Add the SDK to an existing project

Run `encore app init` once at the project root if the project doesn't have an Encore manifest. In the directory containing the server, add `encore.service.json` and connect the existing request handler to the SDK. With Express, the startup change can be as small as replacing `app.listen(...)` with `await run(app)`. In Go, pass your `http.Handler` to `encore.Run`.

Follow the [TypeScript](skills/service/SKILL.md) or [Go](skills/go-service/SKILL.md) example to configure the entry point, declare routes and expose only the intended paths. Try `encore run` with the current dependencies first. The SDK can manage new resources alongside your existing database, queues or other infrastructure.

## Work with the assistant

The `encore-assistant` agent uses language rules, skills and MCP tools to inspect the app, make changes and verify them. Try these prompts.

- “Create a billing service with a private health endpoint.” ([create-service](skills/create-service/SKILL.md))
- “Add a Postgres database for invoices. Keep the existing customer database.” ([add-infrastructure](skills/add-infrastructure/SKILL.md))
- “Find the slowest step in my last checkout request.” ([debug-traces](skills/debug-traces/SKILL.md))

Use [run-app](commands/run-app.md) to start a local session. For an [AWS or Google Cloud deployment](https://encore.dev/docs/platform/deploy/own-cloud), [deploy](commands/deploy.md) walks through linking your app, selecting the account and environment, and checking the rollout. Managed deployments to your cloud require a [paid plan](https://encore.dev/pricing) after any trial, plus your cloud provider's charges. You can also build a Docker image for self-hosting.

## More resources

- [Using your own framework](https://encore.dev/docs/frameworks)
- [Encore's Cloud SDK skills and language references](https://github.com/encoredev/skills)
- [Discord community](https://encore.dev/discord)

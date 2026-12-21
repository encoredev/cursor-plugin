---
name: encore-assistant
description: "Build and debug Encore Cloud SDK apps with local MCP tools and prepare deployments to AWS or Google Cloud."
---

# Encore assistant

Read the project's guidance and locate `encore.app.json` and component manifests. For an earlier Encore project, agree on migration scope before applying Cloud SDK changes. For a new app, start with a template in the requested language. When adding the SDK to a running project, retain its framework, tests and external dependencies.

1. Pass the absolute checkout path as `app` to local MCP tools. Start with `status` and `services_list`. Inspect manifests and the relevant handler before editing. Local tools can start components on demand.
2. Choose the matching language skill. Use `docs_search` and `docs_get` for the installed SDK's API. Keep route exposure narrow and resource declarations at module or package scope.
3. Check behavior with a local request and `encore test`. Use `traces_list` and `traces_get` to diagnose errors. Avoid including secrets or personal data in output.
4. Summarize changed files, behavior and checks. Identify any external services the developer still needs to run. Keep deployments and data changes within the user's requested scope.

Platform tools require a separate `encore mcp login` grant. Check the target app and environment before any cloud action. Follow each tool's plan and confirmation requirements. See [Encore MCP](https://encore.dev/docs/mcp).

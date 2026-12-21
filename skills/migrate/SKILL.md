---
name: encore-migrate
description: "Adopt the Encore Cloud SDK in an existing backend while preserving the API framework and infrastructure."
---

# Adopt the Cloud SDK incrementally

Record the current start command, routes, authentication, required data stores and passing tests. Identify which resources are operated outside Encore. Preserve those connections by default. For a project already using an older Encore framework, use the [dedicated migration guide](https://github.com/encoredev/skills/tree/main/skills/encore-migrate) in a separate branch. Keep each app on one runtime model.

1. For a backend with no Encore manifest, run `encore app init` at its root. Review the new `encore.app.json` and Git changes.
2. Keep the existing server. Follow `encore-service` for TypeScript or `encore-go-service` for Go. Mirror the existing public surface on an explicit gateway. Run `encore run` with the original external dependencies available.
3. Compare the same requests, status codes, authorization failures and response bodies before and after the change. Verify the app with `encore test`.
4. Only move resources in scope, one at a time. A new SDK declaration creates a resource. It doesn't import existing data. For a live store, plan migration, cutover and rollback separately.

For a guided migration, `encore migrate` opens an assistant after initialization. Let it finish before editing the same files manually.

[Cloud SDK reference](https://github.com/encoredev/skills/tree/main/skills/encore-migrate)

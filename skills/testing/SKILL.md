---
name: encore-testing
description: "Run TypeScript tests with isolated Cloud SDK resources."
---

# Test a TypeScript service

Keep the project’s runner. For Vitest, add `"@encore.dev/sdk/testing/vitest"` to `test.setupFiles` and make the package’s `test` script run `vitest run`. For Jest, add `"@encore.dev/sdk/testing/jest"` to `setupFilesAfterEnv`. Import `"@encore.dev/sdk/testing/node"` at the start of each `node:test` file.

Run `encore test --services orders` for the example service, then `encore test` from the app root. Verify both the expected response and a side effect such as a row or a recorded publish. Use placeholder values in `secrets.test.toml`. Stub external integrations outside Encore's test environment.

For a quick check through the default gateway, run `encore check 'curl /health -i'`. It starts a temporary instance using the checkout's local data. Use `--no-fail` inside the curl command for expected errors and assert the actual status.

[Cloud SDK reference](https://github.com/encoredev/skills/tree/main/skills/encore-testing)

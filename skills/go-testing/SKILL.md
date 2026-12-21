---
name: encore-go-testing
description: "Run Go tests with isolated Cloud SDK resources."
---

# Test a Go service

Use standard `testing` tests. Import `"sdk.encore.dev/v2/encoretest"`, call `ctx := encoretest.Begin(t)` at the start of each test and pass that context through every SDK operation. For HTTP handlers, attach it with `req.WithContext(ctx)`.

Run `encore test --services orders` for the example service, then `encore test` from the app root. Verify both the expected response and a side effect such as a row or a recorded publish. Use placeholder values in `secrets.test.toml`. Stub external integrations outside Encore's test environment.

For a quick check through the default gateway, run `encore check 'curl /health -i'`. It starts a temporary instance using the checkout's local data. Use `--no-fail` inside the curl command for expected errors and assert the actual status.

[Cloud SDK reference](https://github.com/encoredev/skills/tree/main/skills/encore-testing)

---
name: encore-go-auth
description: "Authenticate requests in Go middleware and propagate identity through a Cloud SDK gateway."
---

# Check identity and access in Go

Keep working framework middleware. Verify the session or token with the project's identity provider and enforce resource permissions in the service. Only accept credentials from the configured source.

When several services share authentication, use a service-hosted gateway. In `gateway.Middleware.OnRequest` from `sdk.encore.dev/v2/gateway`, verify credentials, remove the raw authorization header before forwarding and set only the necessary identity fields in Request Context. Declare a field with `reqctx.NewField` from `sdk.encore.dev/v2/reqctx` and return the error from `gateway.Set`.

Internal calls can skip the gateway. Reject missing identity on protected handlers and check access to the requested object. Avoid logging credentials, including local trace payloads. Use `encore run --redact` where applicable.

Test missing and invalid credentials (401), insufficient permissions (403), and an allowed request. Test the direct service route too.

[Cloud SDK reference](https://github.com/encoredev/skills/tree/main/skills/encore-auth)

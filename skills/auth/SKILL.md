---
name: encore-auth
description: "Authenticate requests in TypeScript middleware and propagate identity through a Cloud SDK gateway."
---

# Check identity and access in TypeScript

Keep working framework middleware. Verify the session or token with the project's identity provider and enforce resource permissions in the service. Only accept credentials from the configured source.

When several services share authentication, use a service-hosted gateway. In `onRequest` from `@encore.dev/sdk/gateway`, verify credentials, remove the raw authorization header before forwarding and set only the necessary identity fields in Request Context. Declare a `Field` from `@encore.dev/sdk/reqctx` and use `req.set` after verification.

Internal calls can skip the gateway. Reject missing identity on protected handlers and check access to the requested object. Avoid logging credentials, including local trace payloads. Use `encore run --redact` where applicable.

Test missing and invalid credentials (401), insufficient permissions (403), and an allowed request. Test the direct service route too.

[Cloud SDK reference](https://github.com/encoredev/skills/tree/main/skills/encore-auth)

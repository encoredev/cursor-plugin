---
name: encore-code-review
description: "Review TypeScript Cloud SDK services for correctness, exposure and deployment risks."
---

# Review TypeScript changes

Compare the diff with current manifests and tests. Prioritize concrete regressions. For each finding, give a file and line, a failing scenario and the smallest correction.

- Does the actual entry point start the SDK? Check that the configured entry or script starts the intended application and imports subscription modules before `run`. Await publishes and handle rejected promises.
- Compare `api.specs` and `api.expose` to the actual routes. Check each published method and authorization on direct service calls.
- Verify stable resource names, bound SQL parameters, compatible migrations, retry-safe subscriptions and secret handling. Flag newly exposed data and unintended changes to externally managed infrastructure.
- Run the relevant `encore test` targets and verify a gateway request. State what remains untested. Do not deploy as part of review.

[Cloud SDK reference](https://github.com/encoredev/skills/tree/main/skills/encore-code-review)

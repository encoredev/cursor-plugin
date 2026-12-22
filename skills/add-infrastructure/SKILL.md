---
name: add-infrastructure
description: "Add a database, bucket, topic, cache, schedule or secret using the Cloud SDK alongside existing dependencies."
---

# Add a resource to a service

Find the owning service and inspect `encore debug meta --format json` for existing declarations. Check which resources are externally managed. Reuse an existing connection or SDK reference when appropriate. Keep live data and unrelated infrastructure in place.

Use `encore-infrastructure` for TypeScript or `encore-go-infrastructure` for Go. For PostgreSQL use the matching database skill. Use literal names and review naming changes carefully because deployments can provision separate resources.

1. Add the declaration and wire it into a real operation. Keep secrets out of commands, source and logs.
2. Check the resulting metadata. Exercise the operation locally with `encore run` and inspect it in `encore dashboard`.
3. Cover success and failure with `encore test`. Report any schema, cloud permission or cost implications before deployment.

Consult [Redis](https://github.com/encoredev/skills/tree/main/skills/encore-redis), [cron](https://github.com/encoredev/skills/tree/main/skills/encore-cron) and [secrets](https://github.com/encoredev/skills/tree/main/skills/encore-secret) for resource-specific options.

[Cloud SDK reference](https://github.com/encoredev/skills/tree/main/skills/encore-getting-started)

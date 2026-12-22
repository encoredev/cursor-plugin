---
name: encore-infrastructure
description: "Declare TypeScript Cloud SDK resources for storage, messaging and secrets."
---

# TypeScript resources

Declare the resources the service needs at module scope with literal names. These examples are independent.

```ts
import { Topic } from "@encore.dev/sdk/pubsub";
import { secret } from "@encore.dev/sdk/config";
import { Bucket } from "@encore.dev/sdk/storage/objects";

export const ordersPlaced = new Topic<{ id: string }>("orders-placed", {
  deliveryGuarantee: "at-least-once",
});
export const invoices = new Bucket("invoices", { versioned: true });

/** Provider API key. Rotate in the provider dashboard and update this service's secret. */
export const providerKey = secret("ProviderKey");
```

- Await `ordersPlaced.publish({ id })` and import subscription modules before `run(app)`. Make delivery handlers safe to retry.
- Keep the invoices bucket private. Validate ownership before each download. Test missing objects and denied access.
- For a local `orders` service, the developer can enter the value at the prompt with `encore secret set orders.ProviderKey`. Use placeholders in tests and configure each deployed environment separately.

Run `encore debug meta --format json` to confirm the declarations. Verify operations with `encore test` and inspect local traces. For more options see [object storage](https://github.com/encoredev/skills/tree/main/skills/encore-bucket) and [secrets](https://github.com/encoredev/skills/tree/main/skills/encore-secret).

[Cloud SDK reference](https://github.com/encoredev/skills/tree/main/skills/encore-pubsub)

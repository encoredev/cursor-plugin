---
name: encore-go-infrastructure
description: "Declare Go Cloud SDK resources for storage, messaging and secrets."
---

# Go resources

Declare the resources the service needs at package scope with literal names. These examples are independent.

```go
import (
	"sdk.encore.dev/v2/pubsub"
	"sdk.encore.dev/v2/secrets"
	"sdk.encore.dev/v2/storage/objects"
)

type OrderPlaced struct {
	ID string `json:"id"`
}

var OrdersPlaced = pubsub.NewTopic[*OrderPlaced]("orders-placed", pubsub.TopicConfig{})
var Invoices = objects.NewBucket("invoices", objects.BucketConfig{Versioned: true})

// Provider API key. Rotate in the provider dashboard and update this service's secret.
var providerKey = secrets.New[string]("ProviderKey")
```

- Pass the request context to `OrdersPlaced.Publish(ctx, &OrderPlaced{ID: id})` and handle its error. Make delivery handlers safe to retry.
- Keep the invoices bucket private. Validate ownership before each download. Test missing objects and denied access.
- For a local `orders` service, the developer can enter the value at the prompt with `encore secret set orders.ProviderKey`. Use placeholders in tests and configure each deployed environment separately.

Run `encore debug meta --format json` to confirm the declarations. Verify operations with `encore test` and inspect local traces. For more options see [object storage](https://github.com/encoredev/skills/tree/main/skills/encore-bucket) and [secrets](https://github.com/encoredev/skills/tree/main/skills/encore-secret).

[Cloud SDK reference](https://github.com/encoredev/skills/tree/main/skills/encore-pubsub)

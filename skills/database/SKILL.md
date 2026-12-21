---
name: encore-database
description: "Add Cloud SDK PostgreSQL to TypeScript, apply migrations and verify queries."
---

# Add Postgres to TypeScript

Keep any independently managed database connected as it is. To add a new database, put a declaration in its own module in the service.

```ts
import { Database } from "@encore.dev/sdk/storage/postgres";

export const db = new Database("items", { migrations: "./migrations" });
```

Beside the declaration, create `migrations/1_create_items.up.sql`.

```sql
CREATE TABLE items (
  id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  name TEXT NOT NULL
);
```

Add new numbered migrations for later changes. Omit the migrations option when an existing tool owns the schema. Use `db.queryRow` with a tagged SQL template to bind parameters and handle a missing row.

Run `encore run` for a new session. If the database was added to an active session, use `encore run new` after checking that restarting is safe. Verify the schema with `encore postgres query --database items 'SELECT id, name FROM items LIMIT 1'`. Cover a write and read with `encore test`.

[Cloud SDK reference](https://github.com/encoredev/skills/tree/main/skills/encore-database)

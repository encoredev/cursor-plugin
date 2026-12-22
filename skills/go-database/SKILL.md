---
name: encore-go-database
description: "Add Cloud SDK PostgreSQL to Go, apply migrations and verify queries."
---

# Add Postgres to Go

Keep any independently managed database connected as it is. To add a new database, put a declaration in its own package-level file in the service.

```go
import "sdk.encore.dev/v2/storage/postgres"

var db = postgres.NewDatabase("items", postgres.DatabaseConfig{
	Migrations: "./migrations",
})
```

Beside the declaration, create `migrations/1_create_items.up.sql`.

```sql
CREATE TABLE items (
  id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  name TEXT NOT NULL
);
```

Add new numbered migrations for later changes. Omit the migrations option when an existing tool owns the schema. Pass the request context to `db.QueryRow` and bind parameters with `$1`, `$2`, and so on. Check the error from `Scan`.

Run `encore run` for a new session. If the database was added to an active session, use `encore run new` after checking that restarting is safe. Verify the schema with `encore postgres query --database items 'SELECT id, name FROM items LIMIT 1'`. Cover a write and read with `encore test`.

[Cloud SDK reference](https://github.com/encoredev/skills/tree/main/skills/encore-database)

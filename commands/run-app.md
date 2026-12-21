---
name: run-app
description: "Run an Encore Cloud SDK app locally, inspect its URLs and verify a route."
---

# Run the app locally

1. Locate `encore.app.json`. Check `encore status` for this checkout's session. Inspect external dependencies and required secrets before starting.
2. Run `encore run` from the app root. Keep the process in the background when using the terminal for further work. Encore starts the declared infrastructure locally. Leave independently managed dependencies in place.
3. Read the actual port and gateway names from the CLI. For a gateway called `api` with a public `/health` route, try `curl -i http://api.localhost:4000/health`. A direct service request such as `curl -i http://localhost:4000/orders/health` skips the gateway and can reach private routes.
4. Check the status and response body. Use `encore dashboard` for traces, or `encore explain` with the error code for startup errors.
5. Report the working URL. Detaching leaves a session running. Use `encore run stop` to shut down a session you started when finished with it.

[Cloud SDK reference](https://github.com/encoredev/skills/tree/main/skills/encore-run)

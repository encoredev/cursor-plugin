---
name: debug-traces
description: "Locate errors or slow requests using Encore Cloud SDK local traces, logs and propagation checks."
---

# Diagnose a request

1. Set `app` to the absolute checkout path for local tools. Use `status` and `services_list` to identify the service, gateway, port and any startup errors.
2. Use `traces_list` to locate a recent failing request. If necessary, reproduce it locally through the intended gateway using a safe request. Use `encore run --redact` if payloads contain sensitive fields.
3. Open the selected trace with `traces_get`. Identify the first failing span and follow its parent requests. For latency, compare database, external HTTP and queue spans with a known good request. Correlate with `logs` using the same time window.
4. Use `propagation` to find gaps between services. A successful direct service call can still fail through the gateway because of exposure, CORS or authentication.
5. Verify the fix with the same input and compare the two traces. Report timings and relevant errors without raw credentials or personal data.

If MCP is unavailable, inspect the request with `encore dashboard`. For hosted incidents, check the selected environment and use separately authorized Platform tools.

[Cloud SDK reference](https://github.com/encoredev/skills/tree/main/skills/encore-observability)

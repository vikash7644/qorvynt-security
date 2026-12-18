# CLOUD-001 — Public compile endpoint has no application-level rate limit

- **Severity:** Medium (conditional on enabling the compiler binding)
- **Component:** `cloud/worker/index.mjs`
- **Reviewed source:** QORVYNT feature branch, commit `b0333a38ada8a977c16a5bc2a0d79a2738f6498e`
- **Status:** Open; deployment guard currently prevents compilation

## Summary

The Worker validates request size and applies a compiler timeout, but the compile route does not enforce a per-client request quota or rate limit. It also does not authenticate callers. The CORS allowlist only controls browser access; it is not an access-control boundary because non-browser clients can call the endpoint directly.

If a compiler service binding is connected and the endpoint is made public, an unauthenticated caller could submit repeated bounded compile requests and consume compiler CPU/time or service quota.

## Existing mitigations

- Request body is capped at 64 KiB.
- Compiler request timeout is 10 seconds.
- Compiler response is capped at 256 KiB.
- The Worker returns HTTP 503 when `env.COMPILER` is not configured.
- `cloud/wrangler.toml` currently leaves the compiler service binding commented out.

These controls reduce individual-request impact and currently fail closed, but they do not provide aggregate per-client protection after deployment.

## Recommended remediation before enabling the compiler binding

1. Add edge rate limiting (Cloudflare rate-limiting rules) or a correctly configured Durable Object-based per-IP token bucket.
2. Add global concurrency/queue limits so distributed callers cannot exhaust the compiler service.
3. Define request quotas and clear 429 responses with `Retry-After`.
4. Monitor abuse signals without logging submitted source or secrets unnecessarily.
5. Add integration tests for limit boundaries and concurrent requests.

Do not implement a process-memory-only counter as the security control: Worker instances are distributed and ephemeral, so such a counter is not a reliable global limiter.

## Validation status

The current Worker tests cover body size, timeout/error sanitization, response size, CORS, and fail-closed behavior. No rate-limit implementation or rate-limit test was found in the reviewed Worker source. This finding should be retested after the compiler binding is deployed behind the selected edge controls.

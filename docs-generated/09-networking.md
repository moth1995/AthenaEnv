# Networking

## Module stack
- `Network`: link/IP bring-up and DNS lookup.
- `Request`: HTTP/HTTPS sync + task-based async operations.
- `Socket`: low-level socket API.
- `WebSocket`: native WS/TLS wrapper.

## Request behavior highlights
- Constructor defaults include timeout/user-agent/TLS verification/follow redirects (`src/js_api/ath_request.c`).
- Supports sync `get/head/post/download` and async variants.
- Async readiness checked via `ready(timeout, transferTimeout)`.
- `headers` setter limits to 16 entries (explicit check).

## TLS
- Build uses BearSSL when static network enabled (`Makefile`, `src/net/ath_tls.c`).
- `Request.verifyTLS` property controls HTTPS verification for request flow.
- `WebSocket` constructor supports `{ verifyTLS }`; property is read-only after creation.

## Confidence
- Function names and defaults: **Explicit**.
- Full HTTP feature parity/edge cases: **Partially inferred** without runtime tests.

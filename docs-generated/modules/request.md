# Module: Request (class)
- **Classification**: Public
- **Why it exists**: HTTP(S) client abstraction with sync and async APIs.
- **Source files**: `src/js_api/ath_request.c`, internals `src/request.c`, `src/net/ath_http.c`, `src/net/ath_tls.c`.

## Exposed symbols
Constructor `Request`, properties `keepalive`, `useragent`, `userpwd`, `timeout`, `verifyTLS`, `followRedirects`, `headers`; methods `get`, `head`, `post`, `download`, `asyncGet`, `asyncPost`, `asyncDownload`, `getAsyncData`, `getAsyncSize`, `ready`.

## Dependencies
Network init, task manager for async paths, TLS layer.

## Dependents
`bin/request*.js`, `bin/async_request.js`, app updater/store scripts.

## Usage patterns
- Sync: call method and use returned `{text,status_code,headers?}`.
- Async: start async op, poll `ready`, then consume `getAsyncData`/size.

## Gotchas
- Header array max 16 entries.
- Manual polling required; timeout semantics are nontrivial.

## Open questions
Thread/task cancellation semantics on script exceptions.

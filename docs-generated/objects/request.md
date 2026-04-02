# Object: Request
- **Fully qualified name**: `Request.Request` (global alias: `Request`)
- **Defined in**: `src/js_api/ath_request.c`
- **Related**: `Network`, `Socket`, `WebSocket`

## Description
HTTP(S) client instance with mutable transfer settings.

## Signature
`new Request()`

## Parameters
None.

## Properties
`keepalive`, `useragent`, `userpwd`, `timeout`, `verifyTLS`, `followRedirects`, `headers`.

## Methods
`get`, `head`, `post`, `download`, async variants, `ready`, async result accessors.

## Return values
Sync methods return response object with `text` + `status_code` (+ optional headers).

## Side effects
Async methods spawn Athena tasks and mutate internal transfer buffers.

## Evidence
`src/js_api/ath_request.c`.

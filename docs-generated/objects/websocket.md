# Object: WebSocket
- **Fully qualified name**: `WebSocket.WebSocket` (global alias: `WebSocket`)
- **Defined in**: `src/js_api/ath_websocket.c`
- **Related**: `Network`, TLS backend

## Description
Native WebSocket connection object.

## Signature
`new WebSocket(url, options?)`

## Parameters
| Name | Type | Req | Notes |
|---|---|---:|---|
| url | string | yes | endpoint URL |
| options | object | no | supports `verifyTLS` |

## Methods
`send(arrayBuffer)`, `recv()`.

## Properties
`verifyTLS` (read-only after construction).

## Evidence
`src/js_api/ath_websocket.c`.

# Object: Socket
- **Fully qualified name**: `Socket.Socket` (global alias: `Socket`)
- **Defined in**: `src/js_api/ath_socket.c`
- **Related**: `Network`

## Description
Low-level socket wrapper over lwIP-like interface.

## Signature
`new Socket(family, protocol)`

## Methods
`connect(host,port)`, `bind(host,port)`, `listen()`, `send(data)`, `recv(length)`, `close()`.

## Constants
`AF_INET`, `SOCK_STREAM`, `SOCK_DGRAM`, `SOCK_RAW`.

## Evidence
`src/js_api/ath_socket.c`.

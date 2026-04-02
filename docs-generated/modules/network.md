# Module: Network
- **Classification**: Public
- **Why it exists**: Bring-up/teardown IP networking and DNS resolution.
- **Source files**: `src/js_api/ath_network.c`, internals `src/network.c`, `src/net/*`.

## Exposed symbols
`init`, `getConfig`, `getHostbyName`, `deinit`.

## Dependencies
ps2ip/netman/lwIP layers.

## Dependents
Request/Socket/WebSocket flows and any script requiring connectivity.

## Usage patterns
`Network.init()` (DHCP) or `Network.init(ip,mask,gw,dns)` then use request/socket APIs.

## Gotchas
`init` only accepts 0 or 4 args (explicit check).

## Open questions
Behavior differences across network adapters/build variants.

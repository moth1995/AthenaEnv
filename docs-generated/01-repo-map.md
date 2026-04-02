# Repository Map

## Top-level structure (inspected)
- `src/` core runtime, native subsystems, JS bindings.
- `src/js_api/` QuickJS C modules exposed to JS (`ath_*.c`).
- `src/native_compiler/` AOT JS→MIPS compiler backend.
- `src/net/` HTTP/TLS/WebSocket transport internals.
- `src/quickjs/` vendored QuickJS fork.
- `src/include/` Athena public/internal C headers.
- `bin/` runnable JS samples and assets.
- `docs/` existing project docs.
- `ee_modules/`, `iop_modules/` third-party/auxiliary PS2 modules.
- `tools/` utility scripts.

## Key code ownership map
- Runtime/bootstrap: `src/main.c`, `src/js_api/ath_env.c`.
- Public JS API surface: `src/js_api/*.c`.
- 3D renderer: `src/render.c` + `src/js_api/ath_render.c`.
- Tilemap renderer: `src/tile_render.c` + `src/js_api/ath_sprite.c`.
- Networking: `src/network.c`, `src/request.c`, `src/net/*`, JS in `ath_network.c`, `ath_request.c`, `ath_socket.c`, `ath_websocket.c`.
- Native compiler: `src/js_api/ath_native.c` + `src/native_compiler/*`.

## Build composition summary
`Makefile` conditionally compiles modules via flags:
- `GRAPHICS`, `AUDIO`, `STATIC_NETWORK`, `STATIC_KEYBOARD`, `STATIC_MOUSE`, `MPEG_VIDEO`, `NATIVE_COMPILER`, `ODE_PHYSICS_COLLISION`, etc.

This means API availability is **build-variant dependent** (explicit in `Makefile` and `#ifdef` sections in `ath_env.c`).

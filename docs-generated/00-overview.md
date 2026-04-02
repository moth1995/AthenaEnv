# AthenaEnv Overview

## What AthenaEnv is
AthenaEnv is an **embedded JavaScript execution environment for PS2 (EE + IOP)** built around a modified QuickJS runtime plus a large set of PS2-native C modules bound into JavaScript.

- **Explicit evidence**: runtime/bootstrap and module registration in `src/js_api/ath_env.c`, startup in `src/main.c`, build composition in `Makefile`, API exposure in `src/js_api/*.c`.
- It exposes both low-level platform operations (`System`, `IOP`, raw sockets, native symbol calls) and higher-level rendering/game helpers (`Render`, `TileMap`, `Shadows`, `Batch`, `SceneNode`, `AsyncLoader`).

## Recommended classification
**Hybrid Runtime/SDK/Engine**

### Why
- **Runtime environment**: embeds QuickJS, script loader, global injection (`run_script`, `JS_NewCustomContext`, `globalThis.*`) in `src/js_api/ath_env.c`.
- **SDK**: broad hardware/service APIs (storage, IOP modules, pads, network, video, sound, native ERL loading) in `src/js_api/ath_system.c`, `ath_iop.c`, `ath_network.c`, etc.
- **Engine-like subsystems**: 2D/3D rendering pipelines, scene graph, batch renderer, async resource loading, tilemap VU1 pipeline in `src/render*.c`, `src/tile_render.c`, JS bindings in `ath_render.c`, `ath_sprite.c`.

## Target users
- PS2 homebrew developers wanting JavaScript-first development.
- Contributors extending PS2 bindings or runtime internals.
- Reverse engineers studying JS↔native bridging on constrained hardware.

## Major subsystems
1. **Runtime Core**: QuickJS integration, module loading, global bootstrap.
2. **Platform/System**: filesystem/devices/disc/memory/temp/native calls.
3. **IOP + Module Management**: reset/load/query PS2 IOP modules.
4. **Input**: Pads (+ DS3/DS4 where enabled), keyboard, mouse.
5. **Graphics 2D/3D**: Screen, Draw, Image, Font, Render, TileMap, Shadows.
6. **Physics**: ODE bindings.
7. **Audio/Video**: stream/sfx audio and MPEG playback.
8. **Networking**: network init, HTTP(S), socket, websocket.
9. **Native AOT Compiler**: JS function to R5900 native code (`Native`).

## How developers interact with it
Typical script model:
1. Boot Athena ELF; runtime loads script (`main.js` default) via `run_script`.
2. Runtime injects modules onto `globalThis` (e.g., `Screen`, `Render`, `System`, `Pads`).
3. App configures system/network/render once, then loops via `os.setInterval`/custom loop.
4. Resource/object lifetimes are partly manual (`free`/`dispose` methods on many classes).

See also:
- `README.md`
- `bin/*.js` examples
- `docs/TILEMAP.md`
- `docs/NATIVE_COMPILER.md`

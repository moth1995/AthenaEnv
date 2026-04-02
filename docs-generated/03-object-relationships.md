# Object Relationships

## High-level relationships
- `RenderData` describes geometry/material/texture payload.
- `RenderObject` consumes `RenderData` and participates in transforms/render.
- `Batch` aggregates `RenderObject` references for sorted/group rendering.
- `SceneNode` builds transform hierarchy; can attach children/objects.
- `AsyncLoader` loads model assets and yields `RenderData` to JS callback.

## TileMap model
- `TileMap.Descriptor` = immutable-ish texture/material descriptor.
- `TileMap.Instance` = descriptor + sprite buffer + render/update methods.
- `TileMap.SpriteBuffer` helper creates native-compatible buffers.

## Network model
- `Network` initializes/deinitializes interface.
- `Request` handles HTTP(S) transfer options and sync/async requests.
- `Socket` exposes low-level TCP/UDP-like operations.
- `WebSocket` wraps native websocket context (`ath_ws_ctx_t`).

## Input model
- `Pads.get(port)` returns pad object with stateful methods (`update`, `pressed`, etc).
- Keyboard/mouse are global services (where compiled in).

## Runtime/services relationships
- `System` + `IOP` manage platform and module loading.
- `Thread`/`Mutex` are generic concurrency primitives used by async subsystems.
- `Native` compiler depends on QuickJS bytecode extraction plus backend in `src/native_compiler`.

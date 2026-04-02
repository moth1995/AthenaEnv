# Resource Management

## Manual disposal hot spots
- `Image.free()`
- `RenderData.free()/dispose()`
- `RenderObject.free()/dispose()`
- `AnimCollection.free()`
- `Sound` stream/sfx `.free()`
- ODE entities `.free()` / destroy methods
- `AsyncLoader.destroy()`

## Automatic finalizers
Most class-backed modules define QuickJS class finalizers in `src/js_api/*.c`. These release native allocations when GC occurs.

## Practical guidance
- Prefer explicit disposal for deterministic memory behavior on PS2.
- Avoid retaining stale JS references to freed native objects.
- For async request flows, consume and clear data after completion.

## Shared-buffer caveat
- `Render.vertexList(..., {shareBuffers: true})` and TileMap buffer APIs allow JS/native sharing; mutation timing and lifetime coordination are critical.

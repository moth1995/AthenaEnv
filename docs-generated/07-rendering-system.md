# Rendering System

## Subsystems
- 2D primitives: `Draw`
- Surface/image: `Image`, `ImageList`
- Text: `Font`
- Display state: `Screen`
- 3D: `Render`, `RenderData`, `RenderObject`, `Batch`, `SceneNode`, `AsyncLoader`, `Lights`, `Camera`, `AnimCollection`
- Specialized 2D throughput: `TileMap`
- Shadow projection: `Shadows`

## Pipeline summary
- `Render.begin()` and `Screen` state setup each frame.
- Geometry/material from `RenderData` rendered by `RenderObject`.
- Optional hierarchical updates through `SceneNode`.
- Optional grouped/sorted draw through `Batch`.
- Stats via `Render.stats()` for draw-call/triangle introspection.

## PS2 acceleration notes
- VU1/VU0 usage in renderer and tilemap path (`src/vu1/*.vsm`, `src/render.c`, `src/tile_render.c`).
- Screen exposes GS blending/depth/scissor and mode constants.

## Confidence
- API names: **Explicit** from `src/js_api/ath_*.c`.
- Exact GPU microcode behavior details: **Strongly inferred** from code structure and file names unless stepping runtime.

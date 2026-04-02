# Module: TileMap
- **Classification**: Public
- **Why it exists**: High-throughput 2D quad/tile renderer with VU1-optimized path.
- **Source files**: `src/js_api/ath_sprite.c`, `src/tile_render.c`, `docs/TILEMAP.md`.

## Exposed symbols (explicit)
- Namespace methods: `init`, `begin`, `setCamera`.
- Classes/objects under default export: `Descriptor`, `Instance`, `SpriteBuffer`, `layout` metadata.
- Instance methods: `render`, `replaceSpriteBuffer`, `getSpriteBuffer`, `updateSprites`.
- Descriptor property: `materialCount`.
- SpriteBuffer helpers: `create`, `fromObjects`.

## Dependencies
Screen/render blend state, Image textures, tile renderer internals.

## Dependents
`bin/tilemap.js`, `bin/tilemap_dynamic.js`, `bin/tilemap_particles.js`.

## Usage patterns
Create descriptor once, create/update sprite buffers, render per frame.

## Gotchas
Buffer layout must match native struct stride/offsets (`TileMap.layout`).

## Open questions
Exact validation behavior for malformed descriptor/material objects.

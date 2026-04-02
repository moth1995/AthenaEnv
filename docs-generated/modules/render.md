# Module: Render (+ RenderData/RenderObject/RenderBatch/RenderSceneNode/RenderAsyncLoader)
- **Classification**: Public (advanced)
- **Why it exists**: Hardware-accelerated 3D rendering pipeline exposed to JS.
- **Source files**: `src/js_api/ath_render.c`, internals `src/render.c`, `src/render_batch.c`, `src/render_scene.c`, `src/render_async_loader.c`.

## Exposed symbols (explicit)
### Render namespace
`init`, `begin`, `setView`, `stats`, `resetStats`, `vertexList`, `materialColor`, `material`, `materialIndex`, constants `PL_*`, `CULL_FACE_*`.

### RenderData class
Methods: `setTexture`, `getTexture`, `pushTexture`, `clone`, `updateMaterial`, `free`/`dispose`.

### RenderObject class
Methods: `render`, `renderBounds`, `getBoneTransform`, `setCollision`, `setPhysics`, `free`/`dispose`.

### Batch class
Methods: `add`, `clear`, `render`.

### SceneNode class
Methods: `addChild`, `removeChild`, `attach`, `detach`, `update`.

### AsyncLoader class
Methods: `enqueue`, `clear`, `process`, `destroy`, `size`, `getJobsPerStep`, `setJobsPerStep`.

## Dependencies
Image textures, vector/matrix math, render internals, optional ODE linkage for collision/physics hooks.

## Dependents
`bin/render.js`, `bin/skinning.js`, shadows and higher-level gameplay scripts.

## Usage patterns
Load/create geometry (`RenderData`) → wrap into `RenderObject` → render directly or via `Batch`/`SceneNode`; optionally stream via `AsyncLoader`.

## Gotchas
- Manual freeing recommended.
- Shared buffer mode (`shareBuffers`) changes ownership assumptions.

## Open questions
- Full callback/error semantics of `AsyncLoader.enqueue/process` edge cases.

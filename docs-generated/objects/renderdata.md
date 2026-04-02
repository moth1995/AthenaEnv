# Object: RenderData
- **Fully qualified name**: `RenderData.RenderData` (global alias: `RenderData`)
- **Defined in**: `src/js_api/ath_render.c`
- **Related**: `Render`, `RenderObject`, `Image`

## Description
Container for mesh attributes/materials/textures consumed by renderer.

## Signature
`new RenderData(positions, normals, texcoords, colors, materials, material_indices, options?)`
- Signature form is **Strongly inferred** from constructor wiring and `vertexList` usage.

## Parameters
| Name | Type | Req | Notes |
|---|---|---:|---|
| positions/normals/texcoords/colors | arrays/buffers | yes | geometry channels |
| materials | array/buffer | yes | material records |
| material_indices | array/buffer | yes | index mapping |
| options | object/bool | no | may include `shareBuffers` |

## Return value
RenderData instance.

## Side effects/state
Allocates native buffers and holds texture/material references.

## Ownership/lifetime
Manual `free`/`dispose` recommended; GC finalizer also exists.

## Example
`const rd = Render.vertexList(...);`

## Notes/gotchas
Shared-buffer mode impacts ownership and mutation safety.

## Evidence
`src/js_api/ath_render.c` (`js_render_data_proto_funcs`, ctor, destructor).

# Object: RenderObject
- **Fully qualified name**: `RenderObject.RenderObject` (global alias: `RenderObject`)
- **Defined in**: `src/js_api/ath_render.c`
- **Related**: `RenderData`, `Batch`, `SceneNode`, `ODE` (collision hooks)

## Description
Renderable 3D object wrapper around native render object data.

## Signature
`new RenderObject(renderData)`

## Parameters
| Name | Type | Req | Notes |
|---|---|---:|---|
| renderData | RenderData | yes | geometry/material payload |

## Return
RenderObject instance.

## Methods
`render`, `renderBounds`, `getBoneTransform`, `setCollision`, `setPhysics`, `free`/`dispose`.

## Side effects
Can bind into collision/physics pathways and rendering queues.

## Ownership/lifetime
Explicit dispose recommended.

## Evidence
`src/js_api/ath_render.c` (`js_render_object_proto_funcs`, ctor).

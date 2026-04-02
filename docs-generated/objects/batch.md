# Object: Batch
- **Fully qualified name**: `RenderBatch.Batch` (global alias: `Batch`)
- **Defined in**: `src/js_api/ath_render.c`
- **Related**: `RenderObject`

## Description
Aggregates RenderObjects and submits grouped rendering.

## Signature
`new Batch(options?)`

## Parameters
| Name | Type | Req | Notes |
|---|---|---:|---|
| options | object | no | sorting/behavior options (inferred) |

## Methods
`add`, `clear`, `render`.

## Ownership/lifetime
Keeps JS refs to objects to avoid premature GC.

## Evidence
`src/js_api/ath_render.c` (`JSRenderBatch`, proto funcs).

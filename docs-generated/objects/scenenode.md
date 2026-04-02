# Object: SceneNode
- **Fully qualified name**: `RenderSceneNode.SceneNode` (global alias: `SceneNode`)
- **Defined in**: `src/js_api/ath_render.c`
- **Related**: `RenderObject`, `Batch`

## Description
Scene graph node for hierarchical transforms/attachments.

## Signature
`new SceneNode()`

## Methods
`addChild`, `removeChild`, `attach`, `detach`, `update`.

## State changes
Maintains parent/children/attachments lists and native node pointer.

## Evidence
`src/js_api/ath_render.c` (`JSSceneNode`, proto funcs).

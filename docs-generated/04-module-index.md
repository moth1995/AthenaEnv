# Module Index

Classification key:
- **Public**: directly intended for scripts.
- **Semi-public**: exposed but more advanced/specialized.
- **Internal**: implementation support.

## Core/Public
- System, IOP, Archive, Timer, Thread, Mutex
- Pads, Vector2, Vector3, Vector4, Matrix4
- Screen, Draw, Color, Image, ImageList, Font
- Render, RenderData, RenderObject, RenderBatch, RenderSceneNode, RenderAsyncLoader
- TileMap, Lights, Camera(3D), AnimCollection, Shadows
- Network, Request, Socket, WebSocket
- Sound, Video
- Native
- ODE
- Keyboard, Mouse

## Internal/native support (not direct JS modules)
- `src/render*.c`, `src/tile_render.c`, `src/network.c`, `src/request.c`, `src/net/*`, `src/native_compiler/*`, etc.

For details see `docs-generated/modules/*.md`.

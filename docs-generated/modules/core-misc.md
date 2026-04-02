# Modules: Archive / IOP / Timer / Thread / Mutex / Vector2/3/4 / Matrix4 / Color / Image / ImageList / Font / Draw / Lights / Camera / AnimCollection / Shadows / Socket / WebSocket

- **Classification**: Mostly Public; some advanced/semi-public.
- **Why these exist**: foundational utilities and rendering/math/network primitives.
- **Source files**: `src/js_api/ath_archive.c`, `ath_iop.c`, `ath_timer.c`, `ath_task.c`, `ath_mutex.c`, `ath_vector.c`, `ath_vector4.c`, `ath_matrix.c`, `ath_color.c`, `ath_image.c`, `ath_imagelist.c`, `ath_font.c`, `ath_shape.c`, `ath_lights.c`, `ath_3dcamera.c`, `ath_anim_3d.c`, `ath_shadows.c`, `ath_socket.c`, `ath_websocket.c`.

## Key exposed symbols (non-exhaustive, explicit)
- Archive: `open`, `list`, `extractAll`, `close`, `untar`
- IOP: `newModule`, `loadModule`, `getModule`, `getModules`, `reset`, `getMemoryStats`
- Timer: `new`, `getTime`, `setTime`, `destroy`, `pause`, `resume`, `reset`, `isPlaying`
- Thread: `list`, `kill`, thread object `start/stop`
- Mutex: `lock`, `unlock`
- Vector2/3/4 + Matrix4 math methods and constructors
- Color utilities (`new`, channel setters/getters)
- Image/ImageList constructors and draw/load/process APIs
- Font constructor + `print`/`render`/`getTextSize` + alignment constants
- Draw primitives + list batching
- Lights (`new`, `set`, light type constants)
- Camera(3D) controls (`position`, `target`, `orbit`, etc)
- AnimCollection class
- Shadows projector class + blend constants
- Socket class (`connect/bind/listen/send/recv/close` + AF/SOCK constants)
- WebSocket class (`send`, `recv`, `verifyTLS`)

## Gotchas
- Some names overlap by module (e.g., Camera for 3D vs EyeToy module under different flags).
- Several classes rely on explicit manual cleanup.

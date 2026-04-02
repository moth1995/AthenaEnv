# Module: Screen
- **Classification**: Public
- **Why it exists**: display/framebuffer/render-state control on GS.
- **Source files**: `src/js_api/ath_screen.c`, internals `src/graphics.c`.

## Exposed symbols
`flip`, `clear`, `getMemoryStats`, `getFPS`, `waitVblankStart`, `setVSync`, `setFrameCounter`, `getMode`, `setMode`, `clearColor`, `display`, `getParam`, `setParam`, `alphaEquation`, `initBuffers`, `resetBuffers`, `getBuffer`, `setBuffer`, `switchContext`, `flush`, plus many constants for alpha/depth/modes/formats.

## Dependencies
graphics state internals and GS setup.

## Dependents
Almost all graphics scripts.

## Usage patterns
Configure screen params once, clear+draw+flip each frame.

## Gotchas
Many constants are mandatory for correct blending/depth behavior.

## Open questions
Edge-case behavior of dual context and buffer swapping under mixed 2D/3D.

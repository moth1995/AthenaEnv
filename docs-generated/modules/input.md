# Modules: Pads / Keyboard / Mouse
- **Classification**: Public
- **Why they exist**: Input abstraction for DS2/DS3/DS4 and USB HID.
- **Source files**: `src/js_api/ath_pads.c`, `ath_keyboard.c`, `ath_mouse.c`, core `src/pad.c`.

## Exposed symbols
- Pads namespace: connection/state/constants/event APIs; per-pad object with `update`, `pressed`, `justPressed`, `setEventHandler`.
- Keyboard: `init`, `get`, `setRepeatRate`, `setBlockingMode`, `deinit`.
- Mouse: `init`, `get`, boundary/mode/accel/position APIs.

## Dependencies
IOP modules and optional pademu support.

## Dependents
`bin/pads.js`, `bin/keyboard.js`, `bin/mouse.js`, gameplay scripts.

## Gotchas
Availability depends on build flags and module loading strategy.

# Module: System
- **Classification**: Public
- **Why it exists**: PS2 OS/storage/device/system bridge.
- **Source files**: `src/js_api/ath_system.c`, related `src/system.c`, `src/main.c`.

## Exposed symbols (explicit)
`getBDMInfo`, `mount`, `umount`, `devices`, `listDir`, `removeDirectory`, `moveFile`, `copyFile`, `threadCopyFile`, `getFileProgress`, `rename`, `sleep`, `delay`, `exitToBrowser`, `getMCInfo`, `loadELF`, `checkValidDisc`, `getDiscType`, `checkDiscTray`, `setDarkMode`, `getCPUInfo`, `getGPUInfo`, `getMemoryStats`, `getTemperature`, `nativeCall`, `loadReloc`, `unloadReloc`, `findRelocObject`, `findRelocLocalObject`, type constants (`T_*`, `JS_BUFFER`), `boot_path`, `READ_ONLY`, `SELECT`.

## Dependencies
PS2SDK file/device/disc APIs; ERL reloc symbols.

## Dependents
Most user scripts needing system/files/mount/native interop.

## Usage patterns
- Storage browsing and file copying.
- Invoking native symbols (`nativeCall`).
- Dynamic relocatable module loading.

## Gotchas
- Function signatures are mostly positional.
- `nativeCall` requires careful type descriptor packing.

## Open questions
- Exact error code contracts across all storage backends.

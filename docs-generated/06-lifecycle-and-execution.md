# Lifecycle and Execution

## Process lifecycle
- Program starts in `src/main.c`.
- Initializes allocators/locks/tasks, IOP modules, mount points, config.
- Calls runtime with selected script path.

## Script lifecycle
1. Modules registered in `JS_NewCustomContext()`.
2. Bootstrap code imports modules and sets globals.
3. User script executes as ES module.
4. Event loop (`js_std_loop`) runs timers/workers.
5. On completion/error: `destroy_vm()` frees tasks, compiler state, JS runtime.

## Resource lifecycle patterns
- Many objects have finalizers and explicit `free`/`dispose` methods.
- Async request tasks require polling (`ready`) and data retrieval/cleanup.
- Render/TileMap buffers may reference JS ArrayBuffers; ownership can be shared.

## Build-time lifecycle variation
If module flags are disabled at compile time, APIs are absent from runtime.

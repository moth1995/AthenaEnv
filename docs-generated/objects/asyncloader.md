# Object: AsyncLoader
- **Fully qualified name**: `RenderAsyncLoader.AsyncLoader` (global alias: `AsyncLoader`)
- **Defined in**: `src/js_api/ath_render.c`
- **Related**: `RenderData`

## Description
Cooperative job queue for model/resource loading callbacks.

## Signature
`new AsyncLoader(options?)`

## Methods
`enqueue(path, options, callback)`, `process(stepBudget?)`, `clear`, `destroy`, `size`, `getJobsPerStep`, `setJobsPerStep`.

## Async behavior
Cooperative main-thread processing (explicit comments in code).

## Ownership
Queued callback/path thunks are explicitly cleaned on clear/destroy/finalize.

## Evidence
`src/js_api/ath_render.c` (`JSRenderAsyncLoader`, `LoaderThunk`, proto funcs).

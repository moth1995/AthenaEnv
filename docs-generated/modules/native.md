# Module: Native
- **Classification**: Semi-public (performance-specialist API)
- **Why it exists**: AOT compile JS functions to PS2 native code.
- **Source files**: `src/js_api/ath_native.c`, `src/native_compiler/*`, `docs/NATIVE_COMPILER.md`.

## Exposed symbols
`compile`, `isSupported`, `free`, `getInfo`, `benchmark`, `disassemble`, `struct`.

## Dependencies
QuickJS bytecode extraction and native compiler backend/emitter.

## Dependents
`bin/native_test.js`, performance-critical scripts.

## Usage patterns
Define signature → compile function → call as normal JS function.

## Gotchas
Type signature correctness is mandatory; unsupported JS constructs may fail compilation.

## Open questions
Per-opcode compilation coverage for all modern JS patterns.

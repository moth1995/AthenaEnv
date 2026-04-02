# Object: Native module namespace
- **Fully qualified name**: `Native`
- **Defined in**: `src/js_api/ath_native.c`
- **Related**: `src/native_compiler/*`

## Description
AOT compiler and native struct API.

## Signature (key)
- `Native.compile(signature, fn)`
- `Native.struct(name, fields, methods?)`
- `Native.free(nativeFn)`
- `Native.getInfo(nativeFn)`
- `Native.benchmark(nativeFn, iterations)`
- `Native.disassemble(nativeFn)`

## Parameters/returns
See `docs/NATIVE_COMPILER.md` for explicit type matrix and examples.

## Evidence
`src/js_api/ath_native.c`, `docs/NATIVE_COMPILER.md`.

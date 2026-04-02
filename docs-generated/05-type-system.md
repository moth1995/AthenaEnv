# Type System Notes

## JavaScript runtime types
- QuickJS standard JS types + Athena-enabled BigFloat/BigDecimal operators (`ath_env.c`).
- Athena-specific float literal path (documented in README).

## Native bridge conventions
- Parameters marshaled with `JS_ToInt32`, `JS_ToFloat32`, `JS_ToCString`, `JS_GetArrayBuffer`, etc.
- Return values often primitive/object wrappers created with `JS_New*` functions.

## Native compiler type system (`Native`)
From `docs/NATIVE_COMPILER.md` and `src/native_compiler/*`:
- Scalars: `int`, `uint`, `float`, `int64`, `uint64`, `ptr`, `string`, `void`.
- Arrays: typed array names (e.g., `Float32Array`).
- Structs: declared via `Native.struct()` and referenced by name/self.

## Math structures
- `Vector2`, `Vector3`, `Vector4`, `Matrix4` are JS classes with numeric fields + math methods.
- Used heavily by render/camera/ODE-style APIs.

## Confidence markers
- Native compiler type names: **Explicit** in docs and code.
- Full validation behavior per edge case: **Partially inferred** unless traced in compiler internals for each path.

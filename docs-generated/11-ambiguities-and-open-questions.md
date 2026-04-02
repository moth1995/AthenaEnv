# Ambiguities and Open Questions

1. **Dual Camera module naming conflict**
   - `ath_3dcamera.c` and `ath_camera.c` both register module name `"Camera"`.
   - Build flags likely avoid simultaneous inclusion, but naming collision risk exists.
   - Confidence: **Explicit** (source code).

2. **Some API signatures under-documented in code comments**
   - Many methods rely on positional arguments with weak runtime validation.
   - Confidence: **Explicit**.

3. **Global bootstrap introduces aliases and non-module globals**
   - E.g., `globalThis.Socket = Socket.Socket`, `globalThis.Request = Request.Request`.
   - Can cause import/global inconsistency expectations.
   - Confidence: **Explicit**.

4. **Ownership and post-free behavior**
   - Multiple objects expose `free` plus finalizer cleanup; accidental reuse behavior not always guarded.
   - Confidence: **Strongly inferred**.

5. **Network async timeout semantics**
   - `ready(timeout, transferTimeout)` uses clock arithmetic and transfer flags; units/timing edge cases should be validated in runtime.
   - Confidence: **Strongly inferred**.

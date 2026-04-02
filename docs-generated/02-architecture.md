# Architecture

## Runtime boot path
1. `main()` in `src/main.c` initializes memory/task/lock managers and IOP modules.
2. Boot/config resolution (`athena.ini`, CLI flags, device path handling).
3. `run_script()` in `src/js_api/ath_env.c` creates JS runtime/context.
4. `JS_NewCustomContext()` registers built-ins and Athena modules.
5. Bootstrapping script imports modules and assigns many onto `globalThis`.
6. Target script is evaluated as module; event loop via `js_std_loop`.

## Layer model
- **Layer 0: PS2 SDK + libraries** (gsKit, ps2ip, ODE, audsrv, mpeg, etc).
- **Layer 1: Athena native services** (`src/*.c` engines/managers).
- **Layer 2: QuickJS bindings** (`src/js_api/ath_*.c`).
- **Layer 3: JS application scripts** (`bin/*.js` and user code).

## API exposure model
- Some modules are pure namespace-style exports (`System`, `Screen`, `Render`).
- Some expose constructors/classes (`Image`, `Font`, `RenderObject`, `Request`, `Socket`, `WebSocket`, etc).
- Bootstrap mirrors selected exports into globals (e.g., `globalThis.Request = Request.Request`).

## Conditional module graph
- Runtime always: `System`, `IOP`, `Archive`, `Timer`, `Thread`, `Mutex`, `Pads`, `Vector2/3/4`, `Matrix4`.
- Optional by flags: graphics, audio, ODE, network stack, keyboard/mouse, camera, native compiler, MPEG.

## Data and ownership
- Many wrappers own native allocations and free them in JS finalizers.
- Several APIs also provide explicit `free`/`dispose`, so double-free discipline matters.
- Some async systems are cooperative (e.g., `RenderAsyncLoader`), others spawn tasks (`Request.async*`).

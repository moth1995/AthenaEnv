# Module: ODE
- **Classification**: Semi-public (advanced physics)
- **Why it exists**: JavaScript binding layer over Open Dynamics Engine.
- **Source files**: `src/js_api/ath_ode.c`, `src/include/ath_env.h` ODE structs, vendored ODE libs under `ee_modules/ode/`.

## Exposed symbols
Constructors/types: `World`, `Body`, `Geom*`, `Space`, `JointGroup`, joint constructors, helpers (`geomCollide`, structure creation APIs), plus per-type methods (gravity, step, mass, forces, joints, collision queries).

## Dependencies
ODE native library + Athena wrapper utilities.

## Dependents
`bin/ode_collision.js`, `examples/ode_ray_example.js`.

## Usage patterns
Create world/space/bodies/geoms, step simulation, synchronize with render transforms.

## Gotchas
Extensive API surface; many methods are low-level thin wrappers.

## Open questions
Complete contact/joint parameter defaults and memory ownership for all joint types.

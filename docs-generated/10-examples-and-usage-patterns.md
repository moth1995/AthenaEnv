# Examples and Usage Patterns

Primary sample corpus: `bin/*.js` and `examples/*.js`.

## Observed patterns
- Frame loop with `os.setInterval` + `Screen.flip` (`bin/hello.js`).
- 3D object loading/render (`bin/render.js`, `bin/skinning.js`).
- TileMap descriptor/instance/buffer workflows (`bin/tilemap*.js`).
- HTTP requests and async polling (`bin/request.js`, `bin/async_request.js`).
- WebSocket and socket usage (`bin/websockets.js`, `bin/sockets.js`).
- ODE integration (`bin/ode_collision.js`, `examples/ode_ray_example.js`).
- Native compiler usage (`bin/native_test.js`).

## Documentation vs sample consistency
- README claims broad module set; sample scripts generally align.
- Any API absent in a build variant should be treated as feature-flag dependent.

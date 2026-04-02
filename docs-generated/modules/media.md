# Modules: Sound / Video
- **Classification**: Public
- **Why they exist**: Audio stream/sfx playback and MPEG video control.
- **Source files**: `src/js_api/ath_sound.c`, `ath_mpeg.c`, internals `src/sound_*.c`, `src/mpeg_player.c`.

## Exposed symbols
- Sound module functions: `setVolume`, `findChannel`; constructors/classes for stream and sfx objects with methods (`play`, `pause`, `free`, etc.) and properties (`loop`, `position`, `length`).
- Video class methods/properties: `play`, `pause`, `stop`, `update`, `draw`, `free`, state/info fields (`ready`, `ended`, `playing`, dimensions, fps, frame indexes, loop`).

## Dependencies
audsrv/ogg/vorbis libs; mpeg library.

## Dependents
`bin/sound.js`, `bin/video_playback.js`, `bin/video_as_texture.js`.

## Gotchas
Streaming lifetime must be explicitly managed on memory-constrained target.

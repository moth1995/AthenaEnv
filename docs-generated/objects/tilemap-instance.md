# Object: TileMap.Instance
- **Fully qualified name**: `TileMap.Instance`
- **Defined in**: `src/js_api/ath_sprite.c`
- **Related**: `TileMap.Descriptor`, `TileMap.SpriteBuffer`, `Screen`

## Description
Drawable tilemap instance holding descriptor + sprite buffer.

## Signature
`new TileMap.Instance({ descriptor, spriteBuffer })`

## Parameters
| Name | Type | Req | Notes |
|---|---|---:|---|
| descriptor | TileMap.Descriptor | yes | tile/material metadata |
| spriteBuffer | ArrayBuffer/TypedArray | yes | sprite records |

## Methods
`render(x,y,z?)`, `replaceSpriteBuffer(buffer)`, `getSpriteBuffer()`, `updateSprites(dstOffset, srcBuffer, spriteCount?)`.

## Ownership/lifetime
Holds JS references to descriptor/buffer and native sprite pointer.

## Evidence
`src/js_api/ath_sprite.c` (instance struct, ctor, proto funcs).

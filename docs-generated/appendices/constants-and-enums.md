# Constants and Enums (selected)

## System
`T_LONG`, `T_ULONG`, `T_INT`, `T_UINT`, `T_SHORT`, `T_USHORT`, `T_CHAR`, `T_UCHAR`, `T_BOOL`, `T_FLOAT`, `T_PTR`, `T_STRING`, `JS_BUFFER`, `READ_ONLY`, `SELECT`.

## Pads
Button/state/type constants (`PRESSED`, `JUST_PRESSED`, `SELECT`, `START`, d-pad/buttons, pad type IDs, state IDs).

## Screen
Large constants set for alpha/depth equations, test methods, video modes, interlace/scan modes, color/depth formats, buffer selectors.

## Render
`PL_NO_LIGHTS`, `PL_DEFAULT`, `PL_SPECULAR`, `CULL_FACE_NONE`, `CULL_FACE_BACK`, `CULL_FACE_FRONT`.

## Lights
`AMBIENT`, `DIFFUSE`, `SPECULAR`, `DIRECTION`.

## Socket
`AF_INET`, `SOCK_STREAM`, `SOCK_DGRAM`, `SOCK_RAW`.

## Shadows
`SHADOW_BLEND_DARKEN`, `SHADOW_BLEND_ALPHA`, `SHADOW_BLEND_ADD`.

**Evidence**: `src/js_api/*.c` export lists.

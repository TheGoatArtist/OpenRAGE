# Global sun shadows (`globalshadows2.bin`)

- Game version / build: Steam build `1509967` (`Rage64.exe` 1.0.35.4669), with all DLC.
- Files examined: all 16 `globalshadows2.bin` entries (type `file`) in
  `base/gameresources.resources`, read in memory; dusty8's drawn as a picture in a scratch
  folder, not kept. No shadow data was copied.
- Tools used: Python scripts built on [tools/resources.py](../../../tools/resources.py).
- Confidence: **verified** for the layout and that it is a depth map of the map seen from the sun;
  **inferred** for how the game uses it.
- Date: 2026-11-30

## What we know

The outdoor maps (dusty8, wasteland1, wasteland2, online_meteor and several levels) each have
`maps/game/<…>/<map>/globalshadows2.bin`, all exactly 2,097,216 bytes:

| Offset | Size | What it is |
| --- | --- | --- |
| 0x00 | 64 | A 4 × 4 matrix of **little-endian** floats, by rows |
| 0x40 | 2,097,152 | 1024 × 1024 depths, 16-bit little-endian, by rows |

The matrix takes a world position to shadow map coordinates. Its first two rows give the texture
coordinates, with 0.5 added so the map's centre is 0.5. Its third row gives the depth, also
offset by about 0.5, and its fourth row is (0, 0, 0, 1). For dusty8 the scale is about
3 × 10⁻⁵ per unit, so the map covers about 34,000 units across. The depth row points along
(0.37, −0.47, −0.80), exactly opposite the direction from the map to its sun light
(`lightCenter` (−144, 184, 312) on dusty8's `light_73`), so depth grows away from the sun.

Drawn as a picture, dusty8's depths show the map from the sun's side: the race track's loop, the
buildings along it and the mesas around it. 65,535 marks places with nothing (the cleared value);
the smallest depth is 17.

So this is a **shadow map of the static world from the sun**, baked with the map. Since the static
world's own shadows are baked into its megatextures, this is presumably what puts dynamic models
(characters, vehicles, props) in the shadow of buildings and rocks without drawing the whole world
into a shadow map every frame (inferred).

The other direction, dynamic models' shadows on the baked world, isn't in this file. The game has
settings for it: `r_dimShadowResolution`, `r_dimShadowForceHighQuality` and
`r_dimShadowHeightTweak` ("dim shadows", darkening the baked world where a dynamic object blocks
the sun, inferred from the names).

### Dim shadows (added 2026-12-01)

The executable's readable strings (cvar names and their help text, entity and model settings; the
code itself is encrypted) describe dim shadows further. Their default values aren't next to the
names, so most are unknown:

- **Strength:** `r_dimShadowDensity`, where 1.0 means fully dark shadows and 0.0 none. Neither the
  install's configs nor any file in the archives sets it. The retail console shows its default:
  **1.0**.
- **Shadow buffers:** each model gets its own shadow buffer, at most `r_dimShadowResolution` texels
  (768 by default). `r_dimShadowForceHighQuality` makes all models (1) or none (-1) use the high
  quality version, which models can otherwise allow at close range (`allowHighQualityDimShadows`).
  There are blur coordinates (`windowPosToDimShadowBlur…`), so the shadow is presumably softened,
  and stencil passes, so each pixel is presumably darkened once where shadows overlap (both
  inferred from program and parameter names).
- **Length:** shadows are kept short on purpose. `r_dimShadowHeightTweak` is added to the light's
  height "to prevent long stretched shadows", and 0 gives the true direction. Its default in the
  retail console is **0.9**. A light's
  `dimShadowStretch` above 1 lengthens them back towards the true direction.
- **Reach:** a shadow is projected down only to `dimShadowClipZ` below the model's origin, by
  default one bounding volume. Maps set -15 on some held weapons.
- **Who casts and receives:** models cast them unless they're `noShadow` (`castDimShadows`,
  `castsDimShadows`). Static models accept them by default, others only when set
  (`acceptDimShadows`, "self-dimshadowing"). Breakables can be kept out.

OpenRAGE's engine now draws dim shadows its own way (2026-12-01): the sun's runtime shadow map
holds only dynamic models, since land materials cast no shadows, and the land is multiplied by
`1 - density × 0.88` where that map says the sun is blocked. Taking "full dark" to mean as dark as
the baked shadows, 0.88 was measured on dusty8: the baked shadow of a rail on the track's dirt is
0.21 to 0.26 of the sunlit dirt's brightness on screen, and a model's shadow on the same dirt
matches it (0.23) at 0.88. Like RAGE's, they're shortened (0.9 added to the height of a
second, dim-shadow-only copy of the sun's direction) and fade out below the model, by an
approximation of the clip plane: a fixed drop of 160 units below the part of the model casting
them.
`globalshadows2.bin` isn't used yet.

RAGE's own render programs (2026-12-04, see [../engine/lighting.md](../engine/lighting.md)) settle
the strength: the land multiplies its colour by the dim shadow value plus 0.5, so a full shadow
halves it, in display colour. That's about 0.22 in linear light, matching the measurement above.
They also show that no lit program samples this file, only a debug view. The game presumably reads
it per model on the CPU.

### Decoding the depths (2026-12-04, not solved)

The matrix doesn't explain the stored depths in any simple way. The test points were:

- 508 points on dusty8's ground, from collision traces straight down. Hits on a flat collision floor
  at −1536 that isn't visible ground were left out.
- About 400 entity positions from `dusty8.entities`.

What was checked:

- **Byte order:** little-endian is right. Neighbouring texels differ by 330 on average that way, and
  by 9,100 read big-endian.
- **Layout:** the texture coordinates of the ground points fall between 0 and 1. Drawn beside the
  map, they land on the track's loop with depth growing the same way, and on flat ground the stored
  value changes along the rows (v), as the matrix predicts.
- **The values themselves don't fit.** Nearby flat ground points with similar projected depths read
  values in two separate groups, about 0.34–0.45 and 0.72–0.85 of the 16-bit range. No linear
  mapping, axis swap, flip or scale of the texture coordinates gave a good fit; the best correlation
  was about 0.6 to 0.77.

So the encoding has something more: perhaps a second projection, a split layout or another depth
format.

## Open questions

- How the game compares a model's depth with the map (bias, filtering).
- How the stored depths are encoded (above).
- How the game uses the map per model: one point or several, and whether the change fades.
- Why there's a `2` in the name, and whether a first version exists in older builds.

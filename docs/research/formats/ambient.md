# `.ambient` ambient lighting format

- Game version / build: Steam build `1509967` (`Rage64.exe` 1.0.35.4669), with all DLC.
- Files examined: all 30 `.ambient` entries in the base game's `.resources` archives, unpacked in
  memory and parsed; dusty8's light entity; strings in `Rage64.exe`'s readable data; the RAGE Tool
  Kit's `info.def` and its documentation pages. No lighting data was copied.
- Tools used: Python scripts built on [tools/resources.py](../../../tools/resources.py); the
  retail game's `r_showAmbientLighting 1` for ground truth (one sample, seen from below); OpenRAGE's
  engine experiment, which lights models with these samples.
- Confidence: **verified** for the file layout (every file parses and ends exactly where the
  counts say), that samples are world positions with colours, and that the last colour faces down;
  **inferred** for the order of the other colours and their scale; **verified** for how the
  octree is looked up (below); **unknown** for whether the open-world maps' positions are scaled.
- Date: 2026-11-15

## What we know

RAGE bakes the static world's lighting into its megatextures. Dynamic models (props, vehicles,
characters, which normally aren't megatextured) are lit at runtime instead, and the lighting they
get from their surroundings comes from `maps/game/<…>/<map>.ambient`: samples of light placed around
the map, and an octree that picks one for a point. The game's help for `r_showAmbientLighting`
says it draws "boxes for all the ambient samples, and lines from all dynamic models to their chosen
ambients", so each model takes one sample. The executable also names the lighting channels of
dynamic models: `r_ambientChannelScale` (this ambient light), `r_directChannelScale` (direct light)
and `r_primeLightScale` (the prime light, presumably the sun); `BuildAmbientLighting` and
`BuildGpuAmbientLighting` build the samples, and `r_buildAmbientScale` "scales all build ambient
node values". The Tool Kit has an `info/ambient` entity (`idInfoAmbient`), presumably for placing
samples by hand.

All numbers are **big-endian**.

### File layout

| Offset | Size | Meaning |
| --- | --- | --- |
| 0x00 | 4 | Magic `21 15 57 01` |
| 0x04 | 4 | Number of octree nodes |
| 0x08 | 4 | Number of samples |
| 0x0C | 16 × nodes | The nodes: eight 16-bit children each |
| | 24 × samples | The samples |

A child with the high bit set (`0x8000`) is a leaf, and its low 15 bits are a sample number;
otherwise it's a node number. In every file the counts give the file's size exactly; no child is 0,
leaf numbers stay below the sample count, and node numbers below the node count. dusty8 has 1,925
nodes and 58 samples; the largest, wasteland1, 1,055 samples.

**Looking a point up** (added 2026-11-30, verified on five maps): the root, node 0, covers the
whole range of the 16-bit positions, -32,768 to 32,768 on each axis. Each node halves its box on
all three axes, and the child for a point is x + 2y + 4z, where each is 1 if the point is in the
upper half on that axis (at or above the middle). Walking down from the root ends at a leaf, the
point's sample. Leaves sit 5 to 10 levels deep. This was found by walking the tree from each
sample's own position, for every candidate box (this cube, the samples' box, the cube around them)
and every assignment of axes to the child bits and of halves to 0 and 1. Only this one comes back to
the samples:
- **dusty8:** all 58 samples;
- **ghost_hideout:** 327 of 353;
- **wellspring:** 266 of 300;
- **subway_town:** 328 of 399;
- **wasteland1:** 1,012 of 1,055.

The next best guess (z's halves swapped) manages 47, 112, 129, 182 and 600. On the smaller maps a
sample that doesn't come back lands on a neighbour about 110 units away, so the build gives some
cells to a nearby sample. On wasteland1, 43 samples land on samples about 37,000 units away, not
yet explained. Points outside the cube are clamped to it.

### Sample

| Offset | Size | Meaning |
| --- | --- | --- |
| 0x00 | 3 × 6 | Six RGB colours, one byte per channel |
| 0x12 | 2 × 3 | Position: X, Y, Z as signed 16-bit integers, in world units |

The colours are an **ambient cube**: the light arriving from each of six directions. Their order is
taken to be **+X, −X, +Y, −Y, +Z, −Z** (the order of id's cube maps):

- The sixth faces **down**: `r_showAmbientLighting` draws sample 54 of dusty8 with a black bottom
  face, and its sixth colour is 0. Over all 7,826 samples the sixth colour is black in 86% and grey
  (equal channels, average 3.9) otherwise.
- The first four, horizontal, average 49, 46, 43 alike. The fifth, up, is dimmer (31, 30, 30) and
  bluish outdoors: dusty8's sample 54 has (52, 60, 78).
- From below, sample 54's two visible side faces match its first and third colours, (136, 127,
  123) and (137, 117, 107), so those face neighbouring directions, which rules out orders such as
  +X, +Y, −X, −Y. Which of the two is +X depends on the direction of view, which wasn't recorded,
  so a mirrored assignment isn't excluded.
- The box shows the stored values about as they are, so the colours are taken as sRGB 0–255 at
  scale 1.
- RAGE's model programs (added 2026-12-04, see [../engine/lighting.md](../engine/lighting.md))
  light models with six colours, `channelLight0` to `5`, for +X, −X, +Y, −Y, +Z and −Z. Each is
  weighted by the normal's component along its axis, clamped at 0, so the weights are linear, not
  squared, and the colours are used in display (gamma) colour. That the channels are these samples
  is inferred, but their axis order is the one assumed here.

dusty8's sample 54 is at (1464, −5624, −924), about 500 units from the player start, where the
screenshot was taken. Positions in most maps stay well inside 16 bits. The two open-world maps'
samples span about ±30,000 (wasteland1: X −30,304 to 25,768, Y −29,048 to 28,088), while their
geometry reaches further, so their positions may be scaled or cover only part of the map.

### Lights for dynamic models

The other part of a model's lighting is the map's light entities (`entityDef light_<n>` with
`class = "idLight"` in `.entities`). In the Tool Kit's lighting tutorial, a light of the default
`lightClass`, `LIGHT_NORMAL`, lights both the baked world and dynamic models; `LIGHT_PRELIGHT_ONLY`
only the bake. dusty8 has one light, the sun: `lightType = "LIGHT_PARALLEL"`, `lightColor` with
`g = 0.804` and `b = 0.639` (red left at its default, 1), a `lightRadius` covering the map and a
`lightCenter` giving its direction, much as Doom 3's parallel lights do. Each map also has a
`globalshadows2.bin` (2 MB for dusty8), not studied yet, perhaps the sun's shadows for dynamic
objects.

## Open questions

- Why 43 of wasteland1's samples walk to samples far away.
- Whether +X and +Y (the first and third colours) could be the other way round.
- The scale between a sample's bytes and RAGE's `channelLight` values (`r_ambientChannelScale`).
- The scale the game applies (`r_buildAmbientScale` at build time, `r_ambientChannelScale` at run
  time).
- The open-world maps' positions.
- `globalshadows2.bin` and how the direct light channel uses the lights.

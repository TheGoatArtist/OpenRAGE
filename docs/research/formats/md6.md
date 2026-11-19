# Skeletal models (`.bmd6model`)

- Game version / build: Steam build `1509967` (`Rage64.exe` 1.0.35.4669), with all DLC.
- Files examined: all 305 `baseModel` entries named `generated/md6/.../*.bmd6model` in
  `base/gameresources.resources`, read in memory. The first-person hands
  (`generated/md6/player/hands/hands.bmd6model`) were compared value by value with their text
  source in the RAGE Tool Kit (`base/md6/player/hands/hands.md6mesh`). No model data was copied.
- Tools used: Python scripts built on [tools/resources.py](../../../tools/resources.py), and
  OpenRAGE's engine experiment (a stripped RBDOOM-3-BFG), which loads them as Doom 3 MD5 meshes.
- Confidence: **verified** for the hands: every vertex position, texture coordinate and triangle
  matches the text file exactly, the joints match, and the engine draws them correctly.
  **Verified** that 298 of the 305 models read with the layout below. **Approximate** for the
  third and fourth vertex weights. **Unknown** for a few fields, noted below.
- Date: 2026-11-18

## What we know

RAGE's characters, first-person hands, weapons and other animated things are skeletal models.
Their sources are text (`.md6mesh`, `MD6Version 2`, in the Tool Kit), like Doom 3's `.md5mesh`. The
game ships them compiled, as `.bmd6model` entries of type `baseModel`. `md6Def` declarations put a
mesh together with its animations (`.bmd6anim`, not covered here).

### Layout

Numbers are big-endian. Strings are a 32-bit **little-endian** length then the characters, as in
the archive table. The file is packed, so numbers sit at any offset.

| Offset | What it is |
| --- | --- |
| 0x00 | Magic (`19 36 4D 4D`) |
| 0x04 | A Unix time (April 2011 for the hands) |
| 0x08 | Bounds: minimum and maximum, 6 floats |
| 0x20 | 13 bytes, the same in every model checked |
| 0x2d | The skeleton block (below) |

**Skeleton block.** It starts with 16-bit fields, and the offsets among them count from the block's
start: where the block ends, the joint count, two unknown fields, where the rotations start (0x30)
and where the parents start, then more offsets. Every per-joint array holds the joint count
**rounded up to a multiple of four**. The hands' 47 joints are stored as 48, and the padding
joints are identity, with empty names.

- Rotations: a quaternion (x, y, z, w) per joint, relative to its parent.
- Scales: 3 floats per joint (all 1 in the hands).
- Positions: 3 floats per joint, relative to the parent.
- Parents: 16-bit, -1 for the root.

**After the block:**

- the joint names, in lower case;
- a byte per joint: its index in the order the vertices use;
- a 3 × 4 matrix per joint: the inverse of its rest pose, rows of rotation then translation, in
  plain joint order;
- the model's bounds;
- a 32-bit mesh count, then the meshes.

**Each mesh:** its name, a material name, a byte (always 1), the vertex count and the triangle count
(32-bit), its bounds, the vertices, the triangles (three 16-bit indices each), then 13 bytes. The
header's material is often a generic one (the hands' arm names `genericcharactervmtr`). **After the
meshes** comes a count and each mesh's real material (`models/characters/player/hands`), each followed
by 12 bytes that look like a vertex range.

**Each vertex is 32 bytes:**

| Bytes | What they are |
| --- | --- |
| 0–11 | Position, 3 floats, in the rest pose |
| 12–19 | Texture coordinates, 2 floats |
| 20–22 | The normal, packed in bytes (inferred) |
| 23 | The weights (below) |
| 24–27 | The tangent and its sign (255), packed in bytes (inferred) |
| 28–31 | Four joint indices, in the vertices' joint order; unused ones repeat the first |

The weights are sorted, largest first, and squeezed into byte 23. The second weight is its high four
bits in thirtieths: exactly round(weight × 30) for every vertex of the hands. The third and fourth
are coarse, two bits each, about ninths and sixteenths. The first weight is what's left. The compiler
drops weights under about 0.004.

**Joints** combine the textbook way: a joint's rotation is its parent's rotation times its own, and
its position is the parent's plus its own rotated by the parent. Built like this from the local
values, the rest pose matches the file's own inverse matrices exactly.

### Coverage

298 of the 305 compiled models read with this layout, including the player's hands for every
weapon, the third-person player bodies and the characters. The 7 that don't are vehicle bodies
(`vehicles/class2/player`, `monarch`, `radrod` and others).

### Animations

The Tool Kit's text animations (`.md6anim`, `MD6Version 5`) give, for every frame, every joint's
rotation (a quaternion), scale and position relative to its parent. They also have a header with
the frame count, the frame rate (30), the joint count and bounds, plus the joint list and masks. In
them the `origin` joint sits at (0, 0, 0), while in the mesh's rest pose it's at eye height, so
first-person animations place the arms relative to the camera.

The game's compiled animations (`.bmd6anim`, 6,220 of them) are heavily compressed: the hands' idle
is 4,981 bytes against 358 KB of text. What's known so far:
- a magic, a Unix time, `-1`, then the source file's name (little-endian length);
- the bounds as rounded 16-bit numbers;
- a block of 16-bit fields that starts with its own size (the rest of the file), then the frame
  count, the frame rate and a run of offsets, several of them the same in every file;
- per-joint tables, a `_FRAMESET_` marker and bit-packed data.

The rest isn't decoded. Until it is, OpenRAGE's engine experiment uses the Tool Kit's text
animations.

## Open questions

- The 13 bytes at 0x20, the skeleton block's unknown fields, and the 13 bytes after each mesh.
- The exact scales of the third and fourth weights.
- What's different about the 7 vehicle models.
- The compressed animation format (`.bmd6anim`), past its header.

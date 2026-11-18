# Flash GUIs (`.swf` and `.bswf`)

- Game version / build: Steam build `1509967` (`Rage64.exe` 1.0.35.4669), with all DLC.
- Files examined: `swf/hud.swf`, `swf/damage.swf`, `generated/swf/hud.bswf` and
  `generated/swf/hud.bimage` in `base/gameresources.resources`, read in memory. No GUI content
  was copied.
- Tools used: Python scripts built on [tools/resources.py](../../../tools/resources.py) that
  read the SWF tags, and OpenRAGE's engine experiment (a stripped RBDOOM-3-BFG), whose `idSWF`
  loaded and drew RAGE's HUD.
- Confidence: **verified** for the `.bswf` differences below (with them RAGE's HUD loads and
  draws); **verified** that RAGE's Flash uses ActionScript 2; **inferred** for how the game
  drives the HUD.
- Date: 2026-11-18

## What we know

RAGE's menus and HUD are Flash files run by id's `idSWF`, the same system Doom 3 BFG uses. The
archive holds 101 compiled GUIs as `file` entries `generated/swf/<name>.bswf`. Each has its
texture atlas beside it, `generated/swf/<name>.bimage`. Among them are `hud`, `racegui`, `pause`,
`shell_redo` (the main menu) and a loading screen per map (`loading/<map>`). 29 of them also ship
their source `swf/<name>.swf`, which is zlib-compressed (`CWS`) Flash version 9.

### ActionScript

The Flash files have no AS3 code (`FileAttributes` has the AS3 flag clear, and there are no `DoABC`
tags). Their scripts are ActionScript 2 bytecode in `DoAction` tags (240 in `hud.swf`), which
`idSWF` runs.

### Compiled `.bswf`

The magic is `BSW` and version 16, the same as RBDOOM-3-BFG's `BSWF_VERSION`. The layout matches
Doom 3 BFG's apart from two things:

| | Doom 3 BFG (RBDOOM) | RAGE |
| --- | --- | --- |
| Time stamp after the magic | 8 bytes | 4 bytes |
| After width, height and frame rate | the main sprite | the atlas image's width and height (two 32-bit numbers), then the main sprite |

For `hud`, those are 1280 × 960 at 60 frames a second, and an atlas of 1280 × 2360. That size
matches `hud.bimage`: 3,020,862 bytes is 1280 × 2360 at a byte a texel, plus its 62-byte header.
After these fields the sprite records and the 610-entry dictionary read as Doom 3 BFG's do.

### The HUD

`hud` hangs its parts off the same screen-edge anchor sprites as Doom 3 BFG's HUD (`_bottomLeft`,
`_topRight`, `_center` and so on). **Every part starts hidden or fully transparent:** the
bottom-left panel (`mainWidget`: weapon name, ammo, the ammo clip graphic, the compass), weapon and
ammo selection, the minimap, health items, race widgets, hints, job info and the vehicle parts.
The game must show each one. Many panels have labelled animations. `mainWidget` stops on frame 1
and has `on` (it animates in), `idle` (where it holds) and `off`. Making it visible and playing
`on` shows it as in the game, with the placeholder text its artists left in it.

The ammo clip graphic (`ammoClip`) has one frame label per weapon and ammo kind, such as
`pistol_reg12`, `shotgun`, `ak_regular40`, `rocket` and `sniper5`. The HUD's scripts also define
functions for the game to call, such as `UpdateReticle`, `UpdateWeaponAmmoSelector`,
`UpdateDefibInfo`, `UpdateJobInfo` and `ShowPickupInfo`.

The HUD names three fonts that aren't RAGE font folders: `idginza_narrow_medium2`,
`positype_idsettler_v10.2` and `akagi_semibold`. The archive's `fonts/` has
`idginza_narrow_medium`, `idsettler_regular` and `idakagi_semibold`, among others.

## Open questions

- How the game maps the HUD's font names onto its font folders, and whether RAGE's `48.dat`
  fonts are Doom 3 BFG's format.
- What each HUD function expects, and which parts the game shows on foot.
- Whether RAGE's crosshair is part of the HUD (`reticle` sits inside `interactionIcon`).

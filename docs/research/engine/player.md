# The player: movement, view and first-person hands

- Game version / build: Steam build `1509967` (`Rage64.exe` 1.0.35.4669), with all DLC.
- Files examined: `generated/decls/entitydef/player.decl`, `generated/decls/playerprops/player/default.decl`,
  the weapon declarations (`generated/decls/weapon/weapon/*.decl`) and the maps' `.entities` in
  `base/gameresources.resources`; the RAGE Tool Kit's text animations
  (`base/md6/player/hands/hands/arm/*.md6anim`); retail RAGE's console and screenshots.
- Tools used: Python scripts built on [tools/resources.py](../../../tools/resources.py).
- Confidence: **verified** for the values and rules below unless marked.
- Date: 2026-12-07

## Movement and view

RAGE's player settings are `pm_` cvars, as in Doom 3. Their retail defaults:

| Setting | RAGE | Doom 3 |
| --- | --- | --- |
| `pm_normalviewheight` / `pm_crouchviewheight` (eye) | 87 / 46 | 68 / 32 |
| `pm_normalheight` / `pm_crouchheight` (body) | 90 / 60 | 74 / 38 |
| `pm_bboxwidth`, `pm_usecylinder` | 32, 1 (6 sides, from `player.decl`) | 32, 0 |
| `pm_walkspeed` / `pm_runspeed` / `pm_sprintspeed` / `pm_crouchspeed` | 160 / 280 / 450 / 160 | 140 / 220 / – / 80 |
| `pm_jumpheight`, `pm_stepsize` | 52, 16 | 48, 16 |
| `pm_backSpeedRatio`, `pm_sprintBackSpeedRatio` | 0.75, 0.5 | – |
| `pm_noclipspeed` | 400 | 200 |
| `pm_fatalFallDist` | 384 | – |
| `pm_crouchToggle` | 1 | – |

RAGE moves at its run speed by default and sprints with the sprint button; `pm_walkspeed` is a
slow walk. Gravity comes from the worldspawn (`gravity = 1066` on dusty8, as in Doom 3).

**Sprint** lasts `pm_sprintMaxTime` (3,500 ms) and recharges in `pm_sprintChargeTime` (5,000 ms).
Outside an "instance" it lasts `pm_sprintScaleOutsideInstance` (4) times as long, recharging just as
fast, so still in 5 seconds. RAGE's map types are, in order: instance (0), outdoor (1), race track
(2), town (3) and merge map (4). The scale applies to outdoor maps, those whose worldspawn has
`mapType = "MAPTYPE_OUTDOOR"`: dusty8, wasteland1, wasteland2 and online_meteor. The towns are
`MAPTYPE_TOWN`, and the dungeon levels set none (an instance).

`player.decl` also gives AI perception an eye offset of 86 (32 crouched).

## First-person hands

The hands (`md6/player/hands/hands`, with the held item's model) are placed each frame at the
eye:
- the view origin;
- plus a lag offset that trails the view as the player moves, set by the item declaration's
  `handLag` (`clamp`, `scale`, `retain`, `recenter`), with a matching `handRotation` sway;
- plus `hands_offsetX`, `hands_offsetY` and `hands_offsetZ` along the view axes, all 0 by default.

In the arms' animations the `origin` joint stays at 0 (exported with its initial offset stripped).
In the idle guard the arms span 17 to 49 units ahead and about 6 below to 12 above it.

The hands are drawn with their **own field of view**: the view's times the held item's
`handsFovScale` ("fov scale to use when held in the player's hands"). The cvar `hands_FovScale`
overrides it when it's not 0 (its default). Only the two shotguns set `handsFovScale` (0.595). Every
other item, the fists included, keeps the inventory declaration's default, 0.7. The narrower field
of view magnifies the arms and pushes them further from the centre of the screen, to the bottom.
`hands_depthHack` (0.1) keeps them from being clipped by the world.

Other hands cvars: `hands_lagClamp` (4), `hands_lagScale` (0.0005), `hands_lagRetain` (0.95),
`hands_rotClamp` (12), `hands_rotScale` (0.2), `hands_rotRetain` (−0.0066), `hands_rotRecenter`
(0.015), `hands_meleeOffset` (20, "how many units to offset the melee traces by") and
`hands_meleeComboInterval` (750 ms). The `hands_lag…` and `hands_rot…` cvars only apply with
`hands_usecvars 1` ("Use cvars for hand movement/rotation"); otherwise the item's `handLag` and
`handRotation` are used (inferred from the help text).

## Open questions

- How the lag and sway are computed from `handLag` and `handRotation`.
- How the melee offset and combo interval shape the fists' punches.

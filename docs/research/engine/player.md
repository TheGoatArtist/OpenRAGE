# The player: movement, view and first-person hands

- Game version / build: Steam build `1509967` (`Rage64.exe` 1.0.35.4669), with all DLC.
- Files examined: `generated/decls/entitydef/player.decl`, `generated/decls/playerprops/player/default.decl`,
  the weapon declarations (`generated/decls/weapon/weapon/*.decl`), the arms' model declarations
  (`generated/decls/md6def/player/fp_hands*.md6.decl`) and the maps' `.entities` in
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

The player's **mass** is 185 (Doom 3's is 100). Every RAGE actor has a `mass` setting ("mass of the
actor") that defaults to 185, and `player.decl` doesn't set it, so 185 is what the player's
physics is given.

## The eye and the view's movement

The eye is the body's origin plus `pm_normalviewheight` (87), or `pm_crouchviewheight` (46) while
crouched. It switches between the two at once; the easing described below hides the jump. When
looking up, the eye is lowered by `pm_lookUpTweak` (5, "Depress the view this much when looking up
to avoid clipping into geometry") times the height of the view direction, so by up to 5.
`g_viewNodalX` and `g_viewNodalZ` ("eye distance from the neck") then move it along the view, and
both are 0 by default.

Each game frame, on top of that, RAGE works out a vertical offset for the view, a pitch and a roll
for the view, and an offset for the hands. Times are in milliseconds. `pm_noBob` ("turns off view
bob and weapon sway", 0 by default) sets them all to 0, the crouch easing included.

### Walking bob

**Speed** is the length of the player's horizontal velocity, less that of whatever they stand on.
The bob runs on the ground and in the air alike.

**Strength.** A strength from 0 to 1 ramps up while the player presses forward, back or a strafe
key, and down when they let go. Each change runs in a straight line from its current value, taking
100 ms for a full swing (so from 0.4 up to 1 takes 60 ms). Once it has finished ramping down and the
player has stopped, the cycle is reset: it starts again on the first foot.

**Cycle.** A phase runs from 0 to 1 for each step, alternating feet. Each frame it grows by the
frame's milliseconds times the speed, divided by 1,000 times the stride:
- at up to `pm_walkspeed` (160), the stride is `pm_walkspeed` / 1.7, about 94 units;
- above it, with f = (speed − `pm_walkspeed`) / (`pm_runspeed` − `pm_walkspeed`), the stride is
  `pm_walkspeed` × (1 − f) / 1.7 + `pm_runspeed` × f / 2.3. At the normal 280 it's about 122
  units, so about 2.3 steps a second. Sprinting at 450 carries the same formula on, to about 161.

(Both speeds are multiplied by `pm_hardcoreMoveRatio`, 0.85, in a hardcore movement mode; not
followed further.) A footstep is raised when the phase crosses 0.5. Past 1 the phase wraps and the
foot changes.

**Leaning.** The forward and strafe inputs (each −1 to 1) are smoothed: when one changes, the old
value fades out over 130 ms, halving every 52 ms (the easing below, with time 130, linear 0 and
lambda 0.4).

**Output.** With s = sin(π × phase) and the strength a:
- the view rises by 1.4 × s × a;
- the view pitches down by (0.45 × s + 0.5 × forward) × a degrees;
- the view rolls by (±0.6 × s + 1.5 × strafe) × a degrees. The 0.6 changes sign with each foot,
  and is flipped once more when the first strafe since the cycle reset was to the right.

The hands don't take the walking bob.

### Steps, landings and crouching

These lower or raise the view and the hands alike.

**Steps.** When the body steps up (or down) a stair, the eye would jump with it. The view is instead
lowered by the step and brought back up in a straight line over `g_stepup_time` (100 ms, "time it
takes to move up a single step"). A new step before that's done adds what's left of the old one,
and the total is limited to 2 × `pm_stepsize` (32).

**Landings.** On landing, the speed at which the player hit the ground (along gravity) is reduced
by a factor RAGE's physics gives, presumably for standing in water (inferred). With g the gravity
(1,066 on dusty8) and `pm_fatalFallDist` (384), the dip depends on what drop that speed would come
from:

| Drop the speed comes from (v = √(2 g h)) | Dip | Speed at g = 1,066 |
| --- | --- | --- |
| over 384 | −32 | over 905 units a second |
| over 384 × 0.65 = 249.6 | −24 | over 730 |
| over 384 × 0.65² = 162.2 | −16 | over 588 |
| at least 162.2 × 0.27 = 43.8 | −8 | at least 306 |
| less | none | |

A normal jump (52 high) landing back on flat ground gives the −8 dip. The dip goes down in a
straight line over 150 ms and comes back over the next 300 ms, as in Doom 3, which uses the same
four dips but other limits. The three larger dips also play a landing sound.

**Crouching.** When the body crouches or stands, the eye switches height at once (by 41), and an
offset makes up the difference, then eases away:
- crouching: `player.decl`'s `crouchDecay` (time 230, linear 0.3, lambda 0.2);
- standing: its `standDecay` (time 250, linear 0.9, lambda 0.5).

The easing of a value v started at t₀ is, after t ms:
v × (0.5^(t / (time × lambda)) × (1 − linear) + (1 − t / time) × linear), and 0 after `time`.
Changing again before the easing is over starts from where it is: the new value is the difference
plus what's left, and the time is shortened in proportion to how far the old easing had got (to no
less than 1/60 of it).

### Order and use

Each frame the walking bob is worked out first. Then the step and the landing are added to the view
and the hands, then the hands' lag and sway (below), then a scale (1 unless the game fades it), and
last the crouch easing.

The camera then takes the result, after its kicks and before its screen effects: the view offset is
added to the view's origin in world space, the bob's pitch and yaw (always 0) are added to the
view's angles, and its roll replaces the view's roll, a kick's roll included. A camera can turn this
off, but the player's has it on except in a few special cases. The hands are placed from the view
before this, so they take none of the walking bob.

## First-person hands

The hands (`md6/player/hands/hands`, with the held item's model) are placed each frame at the
eye:
- the view origin;
- plus a lag offset that trails the view as the player moves, set by the item declaration's
  `handLag` (`clamp`, `scale`, `retain`, `recenter`), with a matching `handRotation` sway;
- plus `hands_offsetX`, `hands_offsetY` and `hands_offsetZ` along the view axes, all 0 by default.

The eye is described above. The hands also go up and down with steps, landings and crouching, but
not with the walking bob.

The arms' model declaration (`generated/decls/md6def/player/fp_hands.md6.decl`) has
`offset ( -13.289 0 -15.933 )`: it moves the arms 13.3 units back and 15.9 down in their own frame,
so they sit below and slightly in front of the eye. The cinematic version of the arms
(`fp_hands_cinematic`) sets it back to 0. As in Doom 3's model declarations, the offset is
presumably added to the root joint (inferred).

In the arms' animations the `origin` joint stays at 0 (exported with its initial offset stripped).
In the idle guard the arms span 17 to 49 units ahead and about 6 below to 12 above it, so without
the offset the fists would sit above the middle of the view.

The hands are drawn with their **own field of view**: the view's times the held item's
`handsFovScale` ("fov scale to use when held in the player's hands"). The cvar `hands_FovScale`
overrides it when it's not 0 (its default). Only the two shotguns set `handsFovScale` (0.595). Every
other item, the fists included, keeps the inventory declaration's default, 0.7. The narrower field
of view magnifies the arms and pushes them further from the centre of the screen, to the bottom.
`hands_depthHack` (0.1) keeps them from being clipped by the world.

Other hands cvars: `hands_lagClamp` (4), `hands_lagScale` (0.0005), `hands_lagRetain` (0.95),
`hands_lagRecenter` (0), `hands_rotClamp` (12), `hands_rotScale` (0.2), `hands_rotRetain`
(−0.0066), `hands_rotRecenter` (0.015), `hands_meleeOffset` (20, "how many units to offset the
melee traces by") and `hands_meleeComboInterval` (750 ms). The `hands_lag…` and `hands_rot…` cvars
are used instead of the held item's `handLag` and `handRotation` only with `hands_usecvars 1`
("Use cvars for hand movement/rotation").

### Hand lag and sway

Each weapon declaration's `handLag` and `handRotation` have four settings each: `clamp`, `scale`,
`retain` and `recenter`. A declaration that leaves one out gets 0, except `recenter`, which is 0.05
for both. With nothing held, all are 0, so the hands don't move. The values:

| Item | `handLag` clamp, scale, retain, recenter | `handRotation` clamp, scale, retain, recenter |
| --- | --- | --- |
| fists | 4, 0.0005, 0.95, 0.05 | 12, 0.2, −0.006585, 0.05 |
| pistol | 4, 0.0005, 0.95, 0.05 | 10, 0.125, −0.006585, 0.05 |

Both are worked out once per game frame, with times in milliseconds.

**Sway** turns the hands against the way the view turns, so they trail behind it and settle back.
Pitch and yaw are handled the same way, each on its own:

1. **Settling.** While a sway is set, it is the value it had after the last turn times
   e^(`retain` × the milliseconds since that turn). `retain` is negative, so this decays: with the
   fists', it falls to 0.9 of itself every 16 ms and halves in about 105 ms. Once it's smaller than
   `recenter` (in degrees), it's cleared. If the exponent goes beyond ±700, it's cleared too.
2. **Turning.** If the view turned this frame, by the change of the player's command angle since
   the last command (wrapped to ±180°), the sway moves by minus `scale` times that change. The time
   and the new value are kept for step 1.
3. The pitch sway is multiplied by how upright the player's body is (the height of its up axis,
   clamped to 0–1; 1 when standing).
4. Each is clamped to ±`clamp` degrees, and anything within ±0.00001 becomes 0.

So the angle comes from the player's input, not from the view itself: when the game moves the view
(a teleport), the hands don't sway. Turning steadily by ω degrees a frame, the fists' sway settles
at about −2ω, up to 12°.

**Lag** offsets the hands against the way the player moves:

1. **Hold.** While the player presses a movement key (forward, back, strafe, up or down), or falls
   faster than 10 units a second, the hold factor is `retain`. Otherwise it drops by `recenter` each
   frame, to no less than 0, so with the fists the lag dies away within 19 frames (about a third of
   a second) of letting go.
2. **Push.** The lag moves by minus the player's own velocity (minus the velocity of what they
   stand on) times `scale`.
3. The lag is multiplied by the hold factor and by the upright factor.
4. If it's longer than `clamp`, it's shortened to `clamp`. If it's shorter than 0.00001, it's
   cleared.

The lag is a world-space offset. Running at a steady 280 units a second, the fists settle about
2.7 units behind where they would be; sprinting at 450, they'd settle at 4.3, so they reach the
clamp of 4.

**Placement.** The hands go at the view origin, plus the lag (turned by the sway rotation), plus the
`hands_offset` vector along the view's axes. Their axes are the sway rotation (pitch and yaw, as
angles, in the view's own frame) followed by the view's axes. The lag and sway are multiplied by a
scale that's 1 unless the game fades it (not followed further).

The lag is added to the hands' share of the step, landing and crouch offsets, so all of it turns
with the sway.

## Open questions

- What the landing's water factor is, and the fall damage.
- When the lag and sway scale is faded from 1.
- How the melee offset and combo interval shape the fists' punches.

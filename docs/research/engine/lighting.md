# How RAGE lights its models and draws its dim shadows

- Game version / build: Steam build `1509967` (`Rage64.exe` 1.0.35.4669), with all DLC.
- Files examined: render programs in `base/gameresources.resources`, read in memory and in a
  scratch folder, not kept:
  - `generated/decls/renderprog/charactervmtr.decl`, `vehiclevmtr.decl`, `weaponvmtr.decl`,
    `outside.decl` and `keycharactervmtr.decl` (models);
  - `landunique.decl` and `landuniqueshowglobalshadows.decl` (land);
  - `dimshadowdraw.decl`, `dimshadowstencilfirst.decl` and `dimshadowstencilsecond.decl` (dim
    shadows);
  - their shared include, `decls/renderprogs/global.inc`;
  - the render parameter declarations `generated/decls/renderparm/*.decl`.
- Tools used: Python scripts built on [tools/resources.py](../../../tools/resources.py).
- Confidence: **verified** for what the programs compute, since they're readable shader text;
  **verified** for how a model's lights are built and what `_environment` is; **inferred** where
  marked.
- Date: 2026-12-04

RAGE's archives hold its shader programs as text: each `renderProg` declaration has render state
(blending, depth test, stencil) and a vertex and fragment program in HLSL-like code. They were read
only to learn what the game computes. This note describes that behaviour in our own words; no
program text is copied here or into OpenRAGE's code.

## Model lighting

Characters, vehicles, weapons and outdoor props (`charactervmtr`, `vehiclevmtr`, `weaponvmtr`,
`outside`) light their pixels with the same maths. Only the texture coordinates differ: characters
can blend a second skin, and `outside` unpacks 16-bit coordinates. For each pixel:

1. **Textures.** The model's virtual texture (`_vmtr`) gives three pages:
   - a colour page in a scaled YCoCg form, turned into RGB;
   - a bump page: power in x, the normal's Y in y and its X in w (as Doom 3's normal maps), and a
     scale factor in z;
   - a specular page, RGB, divided by that scale factor (`ScaleSpecular`).

   The scale factors only undo RAGE's runtime compression, so a decoder that already gives plain
   colour and specular, as OpenRAGE's does, doesn't need them.
2. **Normal.** The tangent-space normal is rebuilt from X and Y as in Doom 3 and turned into world
   space.
3. **Reflection.** The view direction is reflected about the normal and looks up a cube map, the
   render parameter `dynamicEnvMap`, by default the image `_environment`. Its mip level comes
   from the power: one minus the power, times four, plus `newPowerScale`, rounded down. Shiny
   (white) power picks the sharpest level.
4. **Shadow factor.** It's read from the **alpha channel of the screen**, where the dim shadow
   passes leave it (below). `primeLightMin` is added and the result is clamped to 0–1.
5. **Light.** Two parts are added together:
   - The **prime light:** the shadow factor times `primeLightColor` times the clamped value of
     (N · `primeLightDir` − 0.2). The 0.2 makes the lit side end a little before the surface turns
     side-on to the light. The program's comments call it the first light, which should point the
     same way as the dim shadow projection: on an outdoor map, the sun.
   - The **channel lights:** six colours, `channelLight0` to `channelLight5`, for +X, −X, +Y, −Y,
     +Z and −Z. Each is weighted by how far the normal points along its axis (the normal's
     component, clamped at 0), so the weights are linear, not squared. This is the ambient cube of
     [../formats/ambient.md](../formats/ambient.md), and the program's axis order matches the order
     assumed there.
6. **Grazing.** Towards grazing view angles, the colour and specular blend to
   `grazingDiffuseColor` and `grazingSpecularColor`, over a band set by `viewGraze`.
7. **Sum.** The light times (reflection × specular × `newSpecularScale`), plus the light times
   (colour × `newDiffuseScale` × 2). The comment says the factor of 2 matches the baked land. The
   specular part is multiplied by all the light, ambient included, although a comment says it was
   meant to use the prime light only.
8. **Fog** is blended in last, and the specular page's alpha is written to the screen's alpha.

Key characters (`keycharactervmtr`) also blend their ambient and direct light between two values by
the vertex's height (`ambientLerp`, `directLerp`).

There's **no colour-space conversion** anywhere: textures, light colours and the result are used as
stored. So RAGE lights in display (gamma) colour, not linear light, and clamps when it writes the
8-bit result.

### Default values

The render parameter declarations give these defaults. No material overrides the scales, and none
of the programs sets them, so the defaults hold unless the game's code changes them at run time:

| Parameter | Default |
| --- | --- |
| `newDiffuseScale` | 1, 1, 1 (doubled in the program) |
| `newSpecularScale` | 2, 2, 2 |
| `newPowerScale` | 0 |
| `viewGraze` | 0, which turns the grazing blend off |
| `grazingDiffuseColor`, `grazingSpecularColor` | 0 |
| `primeLightMin` | 0 |
| `primeLightColor`, `primeLightDir`, `channelLight0`–`5` | 0, set per model by the game |
| `dynamicEnvMap` | the cube image `_environment` |
| `dimshadowfade` | 1 |

The cvars `r_primeLightScale`, `r_ambientChannelScale` and `r_directChannelScale` presumably scale
the prime and channel lights before they reach the programs (inferred from their names and help
text).

### How a model's lights are built

The values above are set per model from the lights that reach it and its ambient sample:

- **Channel lights:** the six colours of the model's `.ambient` sample, each byte over 255, times
  `r_ambientChannelScale`.
- **Prime light direction:** the unit directions to the lights reaching the model, each weighted
  by the length of the light's colour at the model (after `r_dynamicLightingScale`, 1 by default)
  times the light's `dimShadowStretch` (1 unless set, and no map sets it), are summed. The sum's
  height is clamped at 0, then `r_dimShadowHeightTweak` (0.9 by default) is added to it before
  normalizing. So models are shaded from the same steeper direction as the dim shadows, and a
  brighter light (or a larger stretch) tilts less.
- **Prime light colour:** each light contributes its colour times how far its direction lies
  along the prime direction, times `r_primeLightScale`.
- **Direct channels:** what's left of each light is spread over the six channels by its
  direction's components (each over the sum of their absolute values), times
  `r_directChannelScale`, and added to the ambient sample.

A light of type `LIGHT_PRIVATE_PRIME` sets the prime light directly; a model should have at most
one. On an outdoor map with one sun, almost all of the sun goes to the prime light.

`_environment`, the cube the reflections read, is a 128 × 128 cube rendered at run time, with a
second one, `_environment1`, to blend between. Each map's environment declaration (below) also
names a `userEnvMap` and an `ambientEnvMap`.

## The final image

Each map has an **environment declaration** (`generated/decls/env/...`, 180 of them; dusty8's is
`game/dusty8/dusty8_default`, which inherits `env/default`). Its render parameters drive the last
steps of RAGE's image:

- **Colour grading** (`postprocess`):
  1. The scene colour (plus glare) is desaturated towards a weighted grey, (0.33, 0.59, 0.11), by
     `cbDesaturate`.
  2. Each channel goes through a 256-entry table, `_colorBalanceLUT`, built from `cbShadow`,
     `cbMidtone`, `cbHighlight` (colour balance, −100 to 100), `cbColorDodge`, `cbColorBurn`,
     `cbColorMultiply` and `cbColorScreen`.
  3. The result is multiplied by `cbBrightness`.

  `depthBasedColorGrading` can blend the grading out with depth of field. A screen border overlay
  is commented out. Dusty8 desaturates by 0.24 and brightens by 1.12.

  **The colour balance table** is rebuilt from these parameters each frame ("Setup Color
  Grading"), 256 entries by red, green, blue and alpha, each channel from its own component of each
  parameter, and uploaded as the `cbConversionLUT` image. Entry x (0 to 255) is computed like this:
  1. It moves by `cbShadow`. A positive setting is weighted by a bell, 1/3 − ((x − 127.5)/127.5)²/3
     (0 at both ends, 1/3 in the middle); a negative one by (256 − x)/(272 − x). The result is
     rounded down to a whole number.
  2. It moves by `cbMidtone` times (2/3 minus the bell), rounded down.
  3. It moves by `cbHighlight`, weighted by x/(x + 16) when positive or by the bell when negative,
     rounded down.
  4. Dodge, burn, multiply and screen combine into one linear remap. With s = (1 − screen)/burn,
     the value becomes v × multiply × s/(1 − dodge)/255 + (1 − s). (Burn and 1 − dodge each have
     0.00001 added against division by zero.)
  5. The black level b lifts it, as b + (1 − b) × that, and it's stored as a byte, clamped to 0–255.

  With the default settings (no shifts, dodge 0, burn 1, multiply 1, screen 0, black level 0)
  the table is the identity.
- **Fog:** each program ends by blending towards `fogColor`. The fog amount is 2 to the power of
  minus the clamped distance beyond `fogStart` (up to `fogEnd`) times `fogScale`. Dusty8's fog
  colour is a pale blue-grey (0.53, 0.57, 0.64), with a scale of 0.000045.
- **Exposure:** the land program multiplies the baked colour by `exposure` (1.1 on dusty8).
- **Glare and depth of field:** `glareScale`, `glarePreScale`, `skyGlarePreScale` and
  `depthOfField`.

The image is written as it is: there's no tone mapping beyond this.

## Dim shadows

Dim shadows are drawn into the screen's alpha channel before the lit surfaces read it:

- **Per model:** a depth map of the model from the light (`_dimShadow_d`, at most
  `r_dimShadowResolution` texels).
- **Where:** `dimShadowStencilFirst` and `dimShadowStencilSecond` mark the pixels whose surface lies
  inside the model's shadow volume in the stencil buffer: back faces where the depth test fails,
  then front faces, leave a 1 there. `dimShadowStencilClear` resets the stencil to 0 except where
  it's 2, which is presumably how surfaces that don't accept dim shadows (most dynamic models; see
  `acceptDimShadows` in [../formats/globalshadows.md](../formats/globalshadows.md)) are kept out
  (inferred).
- **Draw:** `dimShadowDraw` runs only there. For each pixel it rebuilds the position from the
  screen's depth and projects it into the model's depth map (the `windowPosToDimShadowBlur…`
  matrix). The texture coordinates are clamped to 0.01–0.99, the depth to just under 1, and a
  comparison gives the lit fraction. It writes 1 − `dimshadowfade` × (1 − lit fraction) with a
  **minimum** blend, so where two models' shadows overlap the darker one wins instead of the two
  multiplying.
- **The high-quality version**, `dimShadowDrawHighQuality`, is the one `r_dimShadowForceHighQuality
  1` uses (not read in detail yet).

The surfaces then read the alpha:

- **Land** (`landunique` and its variants) multiplies its baked colour by the alpha plus 0.5,
  clamped to 1, before fog. A full shadow therefore halves the land's colour. The comment explains
  that the baked colour can't be split into the light along the shadow and the rest, so only half
  is taken away. Since RAGE works in display colour, half there is about 0.22 in linear light.
- **Models** multiply the prime light only by the alpha plus `primeLightMin` (above).

The cvar `r_dimShadowDensity` (1 by default) presumably sets `dimshadowfade`, given their matching
descriptions.

## The baked sun shadow map

`globalshadows2.bin` ([../formats/globalshadows.md](../formats/globalshadows.md)) is the render
parameter `globalShadows` (the image `_globalShadowsImage`). Of the programs read, only a debug view,
`landUniqueShowGlobalShadows`, samples it. It takes the world position of each land pixel, projects
it with the four rows `lightProjectionS`, `T`, `R` and `Q`, and shows the map's value at the
projected S and T without dividing by Q. No lit program samples it. So the game presumably uses it
on the CPU, per model, to decide how much of the prime light reaches a model (inferred). That would
fit `renderModelInfo`'s setting for lighting and shadowing a group of models (a character and its
weapons) "as a unit".

## Open questions

- `primeLightMin`, and what is rendered into `_environment`.
- How the game uses the baked sun shadow map per model, and how its depths are encoded (see
  [../formats/globalshadows.md](../formats/globalshadows.md)).
- The blur and the high-quality version of the dim shadow draw.

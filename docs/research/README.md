# Research notes

This folder holds what we learn about how RAGE works: its file formats, engine systems and
behavior. Write notes in your own words. Never paste game data or decompiled code (see
[../legal.md](../legal.md)).

## Suggested layout

```
research/
  formats/     one file per file format (e.g. resources-archive.md, megatexture-pages.md)
  engine/      runtime systems (streaming, renderer, physics tick, scripting)
  versions.md  which game builds exist (32-bit, 64-bit, DLC, store versions) and how they differ
```

## Note template

```markdown
# <Format or system name>

- Game version / build:
- Files examined:
- Tools used:
- Confidence: guess / partially verified / verified

## What we know

## Open questions
```

## Notes so far

- [install-inventory.md](install-inventory.md): layout, file types and sizes of a Steam install with DLC
- [toolkit-inventory.md](toolkit-inventory.md): the RAGE Tool Kit's source assets, formats, docs and mod builds
- [formats/resources-archive.md](formats/resources-archive.md): the `.resources` / `.patch` archive format
- [formats/megatexture-pages.md](formats/megatexture-pages.md): the `.pages` megatexture page tree and the `.pageLines` index
- [formats/bimage.md](formats/bimage.md): the `.bimage` texture format, compared with Doom 3 BFG
- [formats/materials.md](formats/materials.md): material declarations and how they point into the megatextures
- [formats/bmodel.md](formats/bmodel.md): the `.bmodel` static model and map geometry format, and how its surfaces reach the megatextures
- [formats/maps.md](formats/maps.md): a map's world BSP (`.proc`) and entities (`.entities`)
- [formats/bcm.md](formats/bcm.md): the `.bcm` collision model format
- [formats/ambient.md](formats/ambient.md): the `.ambient` ambient lighting of dynamic models, and the lights that also light them
- [formats/globalshadows.md](formats/globalshadows.md): `globalshadows2.bin`, each outdoor map's baked sun shadow map of the static world
- [formats/sound.md](formats/sound.md): sound declarations, samples, the streamed audio files and map speakers
- [formats/md6.md](formats/md6.md): the compiled skeletal models (`.bmd6model`): skeleton, vertices and weights
- [formats/swf.md](formats/swf.md): the Flash GUIs (`.swf`, `.bswf`), how they differ from Doom 3 BFG's, and the HUD
- [engine/lighting.md](engine/lighting.md): how RAGE lights its models and draws its dim shadows, from its own render programs
- [engine/player.md](engine/player.md): the player's movement, view, sprint and first-person hands (placement and field of view)
- [engine/megatexture-streaming.md](engine/megatexture-streaming.md): what OpenRAGE's engine already has for megatexture streaming, what's missing, and a proposed pipeline

## First targets

1. ~~**Game install inventory.**~~ Done. See above.
2. **Archive format.** Mostly done for `.resources` / `.patch`; see
   [formats/resources-archive.md](formats/resources-archive.md). `streamed.resources` and
   `.streamed` hold sample audio; see [formats/sound.md](formats/sound.md).
3. **Megatexture page data.** The file layout is done; see
   [formats/megatexture-pages.md](formats/megatexture-pages.md). The image compression inside
   each page is still unknown.

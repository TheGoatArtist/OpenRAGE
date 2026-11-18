# Sounds, streamed audio and map speakers

- Game version / build: Steam build `1509967` (`Rage64.exe` 1.0.35.4669), with all DLC.
- Files examined: the `sample` and `sound` entries of `base/gameresources.resources` (headers and
  declarations, read in memory), `base/streamed.resources` and `base/english.streamed`, and the
  `idSound` entities of `dusty8.entities` and `wasteland1.entities`. Three samples were decoded in
  memory to check the layout: a music track, a weapon sound and a voice line. No audio was saved
  and no declaration text was copied.
- Tools used: Python scripts built on [tools/resources.py](../../../tools/resources.py).
- Confidence: **verified** for the streamed files' layout (their sizes are matched to the byte, and
  whole samples decode with valid ADPCM block headers); **verified** for the WAVEFORMATEX in
  sample headers; **inferred** for the other header fields; **unknown** for how the game drives
  music.
- Date: 2026-11-17

## What we know

### Sound declarations

`sound` entries are named `generated/decls/sound/<sound name>.decl`, 5,678 of them. They use the
same nested `key = value;` syntax as map entities. The keys seen so far:

- `edit.soundFiles`: a count (`num`) and a list (`item[0]` ...) of source file names, such as
  `sound/music/rednoteaudio/Wasteland_Vehicle_Lev1.wav`. Several files mean variants to choose
  from (guess).
- `edit.parms`: `volume { min, max }` (in dB, as in map speakers; -1 in music), `groups` (such as
  `SSG_MUSIC`), `soundChannel` (such as `SND_CHANNEL_MUSIC1`) and `soundShaderFlags`, a list of
  flags such as `SSF_GLOBAL SSF_OMNIDIRECTIONAL SSF_LOOPING SSF_NO_RANDOM_OFFSET SSF_AUTO_RESTART`.

Other keys: `minDistance` and `maxDistance` (in game units: 3,072 and 35,000 for a rocket
explosion), `pitch { min, max, granularity }`, `falloff` (a curve such as `sound/falloffs/slow`),
`shakes`, `lfeVolume`, and `lowPassMinDistance` with `lowPassStrength`. Many declarations give no
distances or volume at all, leaving them to the map speaker that plays them. OpenRAGE's engine
experiment turns declarations into Doom 3 sound shaders and plays them.

Some declarations are marked implicitly generated and are named after the file itself, with
`.wav` in the name (`sound/soundscape/airy/deepshaft_01.wav.decl`). Map entities refer to both
kinds. The biggest folders are voice (`vo/english`, 3,038), ambience (`sound/ambience`, 455) and
map sounds. Music is under `music/`: `music/maps/<map>/level_one`, `level_two`, `level_three`
and `_outro` variants for many maps, plus `music/rednoteaudio/...` and `music/licensed/...`.

### Samples

A source file `sound/<path>.wav` is the `sample` entry `compressed/sound/<path>.idmsa`, with the
path in lower case. There are 6,986 of them. Each entry is only a header, 132 bytes or a little
more. The audio is in a streamed file, found through the entry's language records (below).

The header has one record and one block per language, all big-endian unless noted:

| Offset | What it is |
| --- | --- |
| 0x00 | Magic `6D 7A 72 74` |
| 0x04 | The number of languages: 1 for most samples, 7 for voice lines (8 in the patch, which adds Polish) |
| 0x08 | One byte: 1 for voice lines, 0 otherwise |
| 0x09 | A 24-byte record per language (below) |

Each record:

| Offset in record | What it is |
| --- | --- |
| 0 | The language name in 8 bytes, empty for samples that aren't localized. `japanese` fills all 8, and its terminating zero lands on the next field's first byte |
| 8 | 8 bytes, not understood |
| 16 | The audio's size in bytes (the same as the entry's language record in the archive table) |
| 20 | Where this language's block starts in the header |

Each block:

| Offset in block | What it is |
| --- | --- |
| 0 | A Unix time from April 2011 (the source file's time, inferred) |
| 8, 20, 28 | A count of pairs of ADPCM blocks (the size over twice the block size; at 28 sometimes one less) |
| 37 | The audio's size again |
| 49 | A Windows `WAVEFORMATEX`, little-endian |

So a sample with no language has its block at 0x21 and its `WAVEFORMATEX` at 0x52. The patch
archive repeats all 3,183 voice headers with Polish added, but its English sizes are the same as
the base archive's, and there is no Polish streamed file.

The `WAVEFORMATEX` in every sample checked is **MS ADPCM** (format tag 2): channels, sample rate,
bytes per second, block size, 4 bits per sample, then the usual extra data, which is samples per
block and the seven standard coefficient pairs. The rates are a hair off the usual ones (44,099 and
22,015 Hz). For example, the music track `wasteland_vehicle_lev1` is stereo, with 140-byte blocks of
128 samples, 3,462,480 bytes and 71.8 seconds long. Doom 3 BFG's own PC sounds are MS ADPCM too.

### Streamed files

`streamed.resources` and `english.streamed` have no header and no table. Sample entries in the
archive's table carry language records (see [resources-archive.md](resources-archive.md)), each a
language name and a size:

- an empty name: the audio is in `streamed.resources` (3,797 samples);
- `english`: the audio is in `english.streamed` (3,183 voice samples). Records for French, Italian,
  German, Spanish, Russian and Japanese are also listed, though this install has only English.

**Each streamed file is its records' audio, one after another in table order, each padded to a
multiple of 16,384 bytes except the last.** So a sample's offset is the padded sizes of all earlier
sample records of the same language. This fits the file sizes exactly:
`english.streamed` is 263,432,864 bytes, and the records come to 263,438,336 with the last
one's 5,472 bytes of padding left out. `streamed.resources` is 904,599,568 bytes, against
904,609,792 with the last one's 10,224 bytes left out.

Only `sample` entries count. Some `projectile` and `ammo` entries also have two records with an
empty name, but they are not in the file, and the sizes only fit without them.

OpenRAGE's engine experiment plays samples found this way (a beep, wind, a voice line and a
stereo music track), and they sound right. With these offsets, whole samples decode as MS ADPCM
with every block header valid. The music track
decodes to smooth audio: sample-to-sample steps are 0.16 of its RMS level, where noise would be about 1.4.

The first sample in `streamed.resources` is a grenade's warning beep, which is why the file starts
`00 16 00 A4`. That is an ADPCM block header (predictor 0, delta 22), not a file magic. **The file
holds sample audio only.** The open-world maps' streamed collision, once thought to be here
(see [bcm.md](bcm.md)), must be somewhere else.

### Sounds in maps

Map entities of class `idSound` (inheriting `speaker`) place sounds. dusty8 has 37, wasteland1 573.
Each has a position (`edit.spawnPosition`), a `soundShader` naming a sound declaration, and
`edit.parms`:

- `minDistance` and `maxDistance` (512 and 8,000 in dusty8);
- `volume { min, max }` in dB (-20 to -5 in dusty8);
- `soundShaderFlags` (usually `SSF_LOOPING`).

Some speakers also have `wait` and `random` (seconds between plays, give or take), and
`waitForTrigger`, as Doom 3's speakers do.

dusty8's speakers are wind, insects, birds, balloon camera propellers and crowd cheering.
OpenRAGE's engine experiment places them as Doom 3 speakers, treating their distances as inches,
and they sound right in dusty8. These are
close to Doom 3's `speaker` entities (`s_shader`, `s_mindistance`, `s_maxdistance`, `s_volume`,
`s_looping`).

Other sound classes: `idSoundEnvironment` (17 in wasteland1, with `ReverbGain` and `ReverbDelay`
keys: reverb zones, guess), `idTarget_StartSoundShader`, `idSoundTrigger` and `idSoundDoor`.

**Music** isn't placed as speakers. Race tracks name it in their race entity's `raceSounds`:
dusty8 has `flythroughMusic` `music/dusty8_intro` for the intro fly-through, `inraceMusic`
`music/rednoteaudio/wasteland1_vehicle_level02` during the race, and countdown beeps and an end
horn. Each race has its own `raceSounds`: dusty8 holds seven races (`idVehicleRaceEncounter`,
each in its own layer), all with the same in-race track. wasteland1, wasteland2 and online_meteor
hold race events too (15, 12 and 5), with their own music. The levels'
`music/maps/<map>/level_one` to `level_three` exist only for interior levels (authority_base,
damfac, deadcity, distillery, ghost_hideout, jackal_valley, plaza, power_surge, prison, rcbb and
well). They look like intensity levels chosen by the game during combat (guess, from the names).
No entity names them. The worldspawn's `mapType` doesn't separate race tracks from the open world:
dusty8 is `MAPTYPE_OUTDOOR` like wasteland1.

OpenRAGE's engine experiment loops dusty8's in-race track as the map's music, since it can't run
races yet.

## Open questions

- The other sample header fields.
- How a declaration with several files picks one, and the remaining `soundShaderFlags`.
- How the game picks music levels (`music/dusty8_intro` and the other names in `raceSounds` are
  ordinary sound declarations).
- What `idSoundEnvironment` does.
- The two numbers in the `projectile` and `ammo` entries' records.

# Animation clips and skeletons

How GTA VI stores animation, and how far a clip can be decoded from this dump.
`anim.rpf` holds clip dictionaries whose clips, animation headers and sequence
channel data are decoded; the skeleton itself is not in a clip dictionary.

Why it matters: a port needs animation to make anything move - peds, weapons,
vehicles, cutscenes. Before this track the dump had no animation container, no
clip metadata and no decoded track; `anim.rpf` was only known as "4.4 GB of
`0DRP`".

---

## 1. Two families in `anim.rpf`

Entries are RSC8 bodies (`u64 0`, `u64 0x50000000+offset`, then a family at
`+0x10`). In a 35 MiB sample of the 4.4 GB archive (431 bodies, seven windows):

| family | magic at `+0x10` | sampled | role |
|---|---|---:|---|
| `0DRP` v122 | `30 44 52 50`, version 122 | 156 | cutscene/scenario metadata |
| "zero10" | `+0x10..+0x3F` all zero | 270 | animation clip dictionary |

The boundary sits between `0x10000000` and `0x20000000`: the low region is
cutscene data, the upper region is clips (**observed**, seven windows).
`0DRP` also appears in `navmeshes.rpf` with a different 11-12-class schema, so it
is a generic container, not an animation format.

`0DRP` read with this build's digit-first reversed-tag convention (`9FPR` →
"RPF9") is "PRD" version 0 - **inferred**, the bytes do not spell "PRD".

## 2. `0DRP` v122 is cutscene metadata

```layout
title: 0DRP v122 header
size: 0x50
fields:
  - {at: 0x00, size: 8, type: u64le, name: zero, value: 0, level: proven, note: "RSC8 body header"}
  - {at: 0x08, size: 8, type: u64le, name: root_pointer, level: proven, note: "0x50000000+offset into the body"}
  - {at: 0x10, size: 4, type: "char[4]", name: magic, value: "0DRP", level: observed}
  - {at: 0x14, size: 4, type: u32le, name: version, value: 122, level: observed}
  - {at: 0x18, size: 8, type: u64le, name: zero}
  - {at: 0x20, size: 8, type: u64le, name: count, level: unknown}
  - {at: 0x28, size: 8, type: u64le, name: type_table, level: observed, note: "32-byte records"}
  - {at: 0x30, size: 8, type: u64le, name: second_table, level: unknown}
  - {at: 0x38, size: 8, type: u64le, name: instance_table, level: observed, note: "16-byte records {class, bytes, data}"}
  - {at: 0x40, size: 8, type: u64le, name: data, level: unknown}
  - {at: 0x48, size: 8, type: "u16[4]", name: counts, level: unknown, note: "type / second / instance / fourth"}
```

The type table is a **self-describing class registry**: per class
`{u32 class, u32 class2, u32 declared_size, u32 0, u64 descriptor, u32
descriptor_bytes, u32 aux}` and per descriptor field
`{u32 field_name, u32 offset, u32 type, u32 aux}`. A class descriptor is
byte-identical across different bodies (**observed**, 5 classes / 2 bodies).

Field names hash with **case-sensitive Jenkins one-at-a-time** (identical to
`joaat` for lowercase names). Over 415 distinct field hashes, 74 resolve against
MetaNames + CodeWalker; the resolved vocabulary is scene metadata: `events` 43,
`startTime` 39, `sections` 29, `clipDictionaryName` 19, `clipSet` 19,
`clipName` 11, `blendInDuration` 13, `sceneOrigin` 8. There are no asset-name
strings and no frame counts in this family, so it stores *what to play*, not the
animation.

## 3. Clip dictionary

Root header at body `+0x40` (**observed**, every clip body):
`u16 entries, u16 capacity (= entries+1), u32 1, u64 dictionary block,
u32 11, u32 0, u32 n, u32 0x01000000`.

Clip record (0x90 B) - **proven**, 622/622 in four carved bodies and 1,685/1,685
in the wider census:

| field | offset | meaning | confidence |
|---|---:|---|---|
| `type` | `0x10` | `2` = animation list; type 1 not seen | proven |
| `name_pointer` | `0x18` | `0x50000000+offset`, ASCII `pack:/…` | proven |
| `name_length` / `capacity` | `0x20` / `0x22` | capacity = length+1 in 622/622 | proven |
| `name_hash` | `0x28` | per-clip; not joaat of stem, path or directory | unknown |
| `stem_joaat` | `0x48` | `joaat(last path segment without extension)` - 400/400 | proven |
| `set_hash` | `0x4C` | clip-set hash; 1:1 with the directory path over 622 clips / 34 directories | observed |
| `animation_pointer` | `0x58` | playback-window list or the animation | proven |
| `animation_count` | `0x60` | u16 count, u16 capacity | observed |
| `duration` | `0x68` | f32 seconds, equals the animation duration | proven |

Names occur in two shapes: `pack:/<a>@<b>@…/<stem>.clip` and `pack:/<stem>.clip`;
every sampled clip ends `.clip`. The clip-set hash is confirmed independently:
`joaat("gameplay@locomotion@male_generic@stealth@stand@run@stance_l_w") =
0x9196026b`, the bucket key used next to the clip's stem hash in the
name→object table.

## 4. Animation record

One prefix (0x20) and one common body:

```layout
title: GTA VI animation record prefix
size: 0x20
fields:
  - {at: 0x00, size: 8, type: u64le, name: zero, value: 0, level: proven}
  - {at: 0x08, size: 8, type: u64le, name: zero, value: 0, level: proven}
  - {at: 0x10, size: 4, type: u32le, name: type, level: unknown, note: "1,2,3,4,6,9 observed"}
  - {at: 0x14, size: 4, type: u32le, name: zero, value: 0, level: proven}
  - {at: 0x18, size: 8, type: u64le, name: owner, level: observed}
```

A shorter 0x10 prefix (`u32 type, u32 0, u64 owner`) also "matches" every record
because it reads the same bytes 0x10 later; it produced exactly one duplicate per
record and was rejected (218 headers with it, 196 without).

Common body (**proven**, 196 records):

| field | offset | meaning | confidence |
|---|---:|---|---|
| `block_length` | `+0x00` | 0x140/0x150 on the ML biped set; meaning unknown | unknown |
| `frame_count` | `+0x04` | u16, 2…1,988; equals the sequence frames | proven |
| `sequence_frame_limit` | `+0x06` | u16; a 152-frame clip with limit 79 is stored as 80+73 | proven |
| `duration` | `+0x08` | f32 s; `(frames-1)/duration` = 30.000 for 130/196, 15.000 for 37, 10.000 for 29 | proven |
| `name_pointer` | `+0x10` | `pack:/…anim`, or 0 | observed |
| `sequences` | `+0x30` | array of `0x50000000+offset` | proven |
| `sequence_count` | `+0x38` | 1…3 in the sample | proven |
| `bone_tracks` | `+0x40` | 4-byte-per-track table; zero in some large-dictionary records | observed |
| `bone_track_count` | `+0x48` | 6, 30, 38, 40, 46, 88, 103, 114, 142, 150, 163, 165 | proven |

Census of 196 exported headers: 130 at 30 fps, 37 at 15 fps, 29 at 10 fps;
1 sequence 144, 2 sequences 45, 3 sequences 7.

## 5. Sequence and channels

Sequence header (32 B, then `data_length` bytes) - **proven** for the offsets
below on 307/307 sequences:

```layout
title: GTA VI animation sequence header
size: 0x20
fields:
  - {at: 0x00, size: 4, type: u32le, name: id, level: observed}
  - {at: 0x04, size: 4, type: u32le, name: data_length, level: proven}
  - {at: 0x08, size: 4, type: u32le, name: zero, value: 0, level: proven}
  - {at: 0x0C, size: 4, type: u32le, name: frame_data_offset, level: proven, note: "data-relative; equals the end of the channel parameters"}
  - {at: 0x10, size: 4, type: u32le, name: root_motion_offset, level: proven, note: "header-relative; minus 0x20 for data-relative"}
  - {at: 0x14, size: 2, type: u16le, name: version_word, value: 2, level: unknown}
  - {at: 0x16, size: 2, type: u16le, name: frame_count, level: proven}
  - {at: 0x18, size: 2, type: u16le, name: bytes_per_frame, level: proven, note: "0, 4, 8…80"}
  - {at: 0x1A, size: 2, type: u16le, name: indirect_quantize_ints, level: observed}
  - {at: 0x1C, size: 2, type: u16le, name: quantize_value_bits, level: unknown, note: "54…574; not the per-channel width"}
  - {at: 0x1E, size: 1, type: u8, name: chunk_size, value: 11, level: proven}
  - {at: 0x1F, size: 1, type: u8, name: root_motion_counts, level: proven, note: "high nibble position, low rotation"}
```

Data order is the public GTA V order (**sourced** from CodeWalker/ragekit via
the reference decoder): channel parameters, then
`bytes_per_frame × frame_count` of bits (least-significant bit first), then
channel-list counts and words, then 6-byte root-motion references.

GTA VI differences, each measured:

| difference | evidence |
|---|---|
| **eleven** u16 channel counts, not nine | lists end exactly at `data_length - 6*refs` on 307/307; with nine they are 4-8 B short |
| type 9 exists, count 0 in every sample | 307/307 |
| type 10 has an undecoded parameter block | 299/307; `data_length - known_parameters` |
| type 8 reconstructs a cached quaternion and normalises | worst `|q|-1` 1.19e-7 reconstructed vs 1.1e-3 stored raw |

Channel types 0-8 keep the public meanings: static quaternion / static vector3 /
static float / raw float / quantized / indirect quantized / linear / cached
quaternion 1 / cached quaternion 2. Types 3 (raw) and 6 (linear) did not occur in
307 sequences, so they are **untested**.

## 6. Decoded sample

Worked sequence `anim.rpf@0x100e65010` body `0x1c890`:

```
header  id=f63b4e90 data=902  frame_offset=176  root_motion=934 (=902+0x20)
        frames=80  bytes_per_frame=8  chunk=11  refs=0
counts  [1,0,2,0,13,0,0,5,0,0,0]
params  176 B = 1 static quaternion (12) + 2 static floats (8) + 13 quantized (156)
frames  640 B = 80 × 8
lists    86 B = 22 B counts + 64 B words
```

Decoded 21 channels / 6 tracks. Track 0, frames 0-4 (`out/track-sample.tsv`):

| frame | qx | qy | qz | qw | norm |
|---:|---:|---:|---:|---:|---:|
| 0 | 0.021976 | -0.060573 | -0.026701 | 0.997565 | 1.00000000 |
| 1 | 0.019662 | -0.060573 | -0.027918 | 0.997580 | 1.00000000 |
| 2 | 0.017348 | -0.061506 | -0.030350 | 0.997494 | 1.00000000 |
| 3 | 0.015034 | -0.063370 | -0.032783 | 0.997338 | 1.00000000 |
| 4 | 0.011563 | -0.064303 | -0.036431 | 0.997198 | 1.00000000 |

Validation, 7 carved bodies / 307 sequences / 254,585 frames / 3,950,338
quaternion values: 0 NaN, worst `abs(|q|-1)` = **1.19e-7**, 449 large frame steps
(0.011 %). 442 of the 449 are in sequences that contain a type-8 channel, and the
largest are exact 180° flips on an `[x static, y static, z indirect, w indirect,
cached-2]` track; excluding type 5 and type 8 leaves 81 sequences / 368,063
values with 7 large steps. Types 5 and 8 are therefore the open decode issue -
not the container.

## 7. Skeleton verdict

A clip dictionary stores **bone-track counts** (6…165 in the exported headers)
and a **4-byte-per-track** table pointer (zero in some large-dictionary
records). It stores **no parent indices, no
rest transforms and no bone names**.

The 4-byte table is not a GTA V `{u16 tag, u8 unk, u8 track}` array (byte 3 takes
values like 0x10, 0x2b, 0x2d; track 45 exceeds the tracks in use) and not a
sorted hash list. Its size is exactly `4 × bone_track_count` (**observed**,
412 B for 103 tracks), and its encoding is **unknown**.

The parent tree belongs to the model skeleton (drawable side). The
drawable-geometry track already walks skinned ped geometry (skinning slots
5/6/8/11 on 60 geometries),
so the skeleton resource is reachable there; joining a clip track to a bone then
needs the bone tag/name hash convention.

## 8. What the dump contains

| item | count | scope |
|---|---:|---|
| clips | 1,685 | 270 clip-dictionary bodies, seven 5 MiB windows |
| clip dictionaries | 270 / 431 bodies | seven 5 MiB windows |
| animation headers | 196 | four carved bodies |
| sequences | 255 | four carved bodies (307 in the wider run) |
| `0DRP` bodies | 156 | seven 5 MiB windows |
| clip sets | 34 distinct hashes | 622 clips |

No clip dictionaries were found in 237 sampled entries from `data.rpf`,
`packs.rpf` or `levels.rpf` - `anim.rpf` is the home (**observed**).

## 9. Negative results worth keeping

* **`data.rpf` "anim" entries are weapon drawables.** The 304 `anim` entries in
  the earlier scan match the keyword `anim` inside strings such as
  `Wpn_Anim_SlingLoop`; the six saved `data-anim/*.anim` samples carry
  `w_ar_adb_01_barrel_01_hi.#dr`.
* **The clip name hash at `+0x28` is not joaat.** Stem, full path, path without
  `pack:/` and directory all fail (0/400 each). The stem hash is `+0x48`.
* **Nine channel counts are wrong for GTA VI.** The extra words look like valid
  track words, so a nine-count decoder shifts every word after the third list
  without failing.
* **`0DRP` is not one format.** The same magic carries navmesh data in
  `navmeshes.rpf` with an 11-12-class schema; identify the family by the
  resolved field vocabulary, not by the magic.

## 10. Open

:::open[What are channel types 9 and 10?]
Type 9 has count 0 in all 307 sequences. Type 10 has a parameter block of
`data_length - known_parameters` bytes (299/307 sequences) whose per-channel
record size is not constant across sequences. Experiment: split the gap by
`count10` on a 139-channel family and require an exact division for all 299.
:::

:::open[Why do type-5/type-8 tracks flip 180°?]
449 of 3,950,338 frame steps are large; 442 are in type-8 sequences and the
largest pair `(0,0,-1,0)` with `(0,0,0.0001,-1)`. Experiment: try the cached
component at the word's index before normalising, and re-derive the indirect
table length (`min(ints*32/value_bits, (1<<frame_bits)-1)` is a public guess).
:::

:::open[What is the 4-byte bone-track table?]
Size is exactly `4 × bone_track_count`. It is not a `{u16,u8,u8}` array and not
a sorted hash run. Experiment: dump it for 103- and 163-track bodies and align
entries with the track indices the channel words use.
:::

:::open[Where are parent indices and rest poses?]
Not in a clip dictionary. Experiment: take a skinned ped drawable, decode its
skeleton resource, and test `joaat(bone_name) & 0xFFFF` / full `joaat` against the
clip's bone table.
:::

:::open[Do raw-float and linear channels occur?]
Types 3 and 6 never occurred in 307 locomotion/ML sequences. Experiment: scan
facial and cutscene dictionaries for sequences whose `bytes_per_frame` is large
relative to their channel count.
:::

## Related

- [Resources](03-resources.md)
- [Models](07-models.md)


## Community notes

A drawable-side bone record and skeleton header are reported by the community notes; **sourced**. See [community-notes.md](19-community-notes.md).

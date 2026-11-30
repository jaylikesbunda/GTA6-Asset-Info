# Content census

What the package contains, measured read-only. These are decode and parse counts, not render
counts. See [formats](formats/README.md) for the layouts.

## Assets

| Quantity | Count | Scope |
|---|---:|---|
| TTDB texture descriptors | 357,115 | 57 shards |
| Textures with a readable mip | 324,648 / 352,461 (92.1%) | indexed records |
| Full mip chains | 300,247 | indexed records |
| Drawable models (gated) | 160,604 in 48,579 drawables | package-wide |
| Decoded geometries (gate-proof sample) | 782 / 707 models / 169 drawables | `data.rpf`, `levels.rpf`, `packs.rpf`; 652,496 vertices / 467,554 triangles |
| Materials | 1,062 | bounded `levels.rpf` + `packs.rpf` windows |
| Material effects resolved to shader names | 1,062 / 1,062 | literal token in `shaders.rpf` |
| Parameter records / named | 31,941 / 5,639 (17.7%) | same graph |
| Texture references / stored keys | 7,316 / 21,948 | 0 keys named in the sample |
| Animation clips sampled | 1,685 / 270 bodies | `anim.rpf`; skeleton not in clips |

## Audio

| Quantity | Count | Scope |
|---|---:|---|
| AWC records parsed | 7,159 | every `ADAT` on a 4 KiB boundary; 0 failures |
| AWC streams | 1,606,240 | 1,603,122 with a format chunk; 3,118 marker/aux |
| Opus streams | 1,601,058 | 99.3% of format-bearing payload |
| XMA2 streams | 1,818 | 0.45% |
| PCM float32 streams | 227 | 0.26% |
| PCM16 streams | 19 | 0.001% |
| ADPCM streams | 0 | codec id 1 unused |
| Radio bank names | 78 `Core.RadioStation.*` | verbatim manifest at `audio.rpf+0xB01000` |
| Titles with stored `hash32` | 804 | 804/804 verify |
| Standalone tracks exported | 785 | 781 id-bearing + 4 alternates |
| Long-form station mixes | 6 | includes Worldwide FM at 2:00:31, 361,588 packets |

## Video

| Quantity | Count | Scope |
|---|---:|---|
| Bink files in `movies.rpf` | 515 | 505 `KB2n` + 10 `KB2j` |
| Declared media bytes | 8,831,336,892 | 100% media coverage |
| Total duration | 3 h 56 min 21 s | sum of headers |
| Files with audio | 196 | 229 Bink Audio 2 tracks, 48 kHz stereo |
| Named files | 350 | 324 exact + 26 category-block |
| Films decoded to H.264 | 195 | with a user-supplied decoder |

Classes: sports 233, TV ads 79, FFX 73, Snapmatic 67, arcade 24, shows 23, set dressing 13, music
videos 3.

## World

| Quantity | Count | Scope |
|---|---:|---|
| Collision bodies with `Bounds` | 68 / 200 | `levels.rpf` window |
| BVH nodes / triangle records | 139,804 / 187,824 | same 68 bodies |
| Vertex-decode validation | 9 bodies / 28 children / 50,711 vertices / 77,959 triangles | proven |
| Index validity | 77,959 / 77,959 | every index in range |
| Neighbour pointers | 100% reciprocal | all 28 children |
| Terrain shards / index entries | 57 / 1,026,833 | `.ttpf` |
| Placement records | 97,504 | 2,309 PSIN docs; 2,017 contain placements |
| Placement hashes named | 175 / 6,568 distinct | 3,426 / 97,504 rows |
| Placement → drawable join | 0 / 6,568 | not proven |

## Scripts

| Quantity | Count | Scope |
|---|---:|---|
| `script.rpf` PSIN documents | 1,012 | all `*.pso` from archive `0xc4000` |
| PSIN bytes / records | 3,477,872 B / 92,608 | version 22 |
| Story PSIN documents | 2,309 | repaired corpus |
| Story PSIN bytes / typed records | 75,665,664 B / 473,870 | 40,217 blocks |
| `script.rpf` LSNS | 939,152 B = 58,697 × 16 B | 16-byte records |
| Story LSNS | 9,477,360 B = 592,335 × 16 B | 1-3 tables per file |
| Game natives recovered | 0 | negative |
| Proven opcode semantics | 0 | no instruction stream found |

## Metadata

| Quantity | Count | Source |
|---|---:|---|
| Distinct GXT keys | 54,118 | 12 resources, 6 languages |
| Direct text locations | 323,383 | every locator lands on a bounded UTF-8 string |
| Alternate locations | 3,643 | variant groups |
| Locale variant groups | 1,325 | all accounted for |
| Mission-name / description joins | 97 / 145 | explicit label keys, English |
| Vehicle / ped-animal label joins | 543 / 255 | explicit label keys |
| `gta6.db` files indexed | 16,528 (1.8 GiB) | 202 duplicate SHA-1 files |
| `gta6.db` strings | 3,846,698 | ASCII 3,481,996; GXT 360,698; UTF-16 4,004 |
| `gta6.db` name/hash rows | 182,341 | joaat + crc32 |
| Track titles / artists | 802 / 863 | literal `music.dat` records |

## Render chain

```text
drawable → material → effect → shader program → PSV0 bindings → PSO
```

| Quantity | Count |
|---|---:|
| Shader wrappers in the archive | 26,503 |
| Shader programs in audit scope | 15,432 (11,962 PS, 2,220 VS, 195 GS, 1,055 CS) |
| Unique compute programs | 2,559 |
| Programs bit-exact on GPU | 46 compute + 1 raster pair |
| PSV0 bindings validated offscreen | 94 ranges |

## Stale figures

Some older reports still carry superseded counts. These are the current ones:

- "85 movies decoded / 6.87 GB" → **195** decoded; the 6.87 GB figure predates the priority run.
- "51 strict / 41 proven shaders" → **56 strict / 46 proven** compute.
- "324,648 textures" is a decode count, not a claim that every texture renders.

## Related

- [formats](formats/README.md) - the layouts behind these counts
- [overview](overview.md) - evidence model
- [modding](modding/README.md) - where each asset family lives

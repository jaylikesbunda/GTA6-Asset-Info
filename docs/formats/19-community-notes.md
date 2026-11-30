# Community notes: GTA6-Asset-Info

The public GTA6-Asset-Info notes cross-referenced against this wiki.

Source: [TrinitronClient/GTA6-Asset-Info](https://github.com/TrinitronClient/GTA6-Asset-Info)
(docs only, GPL-3.0, "as of 2026-11-20"), written for the
[SixNG](https://github.com/holdmysocks/SixNG) extractor. Findings are restated,
not copied, and labelled **sourced** until reproduced here.

## 1. Community findings and local coverage

| Area | Finding | Relevant page |
|---|---|---|
| Map metadata | `0x7a` meta resources are self-describing (struct, enum, instance tables; joaat field names; pool refs = block index bits 0-12, offset bits 20+) | [world.md](09-map-data.md) |
| Entities | `ce501483`: position `+0x38`, inverse quaternion `+0x10`, archetype `+0x44` = joaat(model name), scale `+0x54/+0x58` | [world-placement.md](09-map-data.md) |
| LOD | lodLevel HD/LOD/SLOD1-4/ORPHAN_HD, parent index, child count, LOD distances | [world.md](09-map-data.md) |
| Batches | 906,922 batches; 24.9 M prop and 219.5 M grass instances | [world.md](09-map-data.md) |
| Archetype -> drawable | `82d6fc83`; 15,412 / 92,925 linked | [world-placement.md](09-map-data.md) |
| Interiors | 2,590 instances, 1,706 archetypes, 453 K entities; 1,667/1,704 linked to collision | [world.md](09-map-data.md) |
| Lights | `27922c43` / `f54b227b`; GTA V light-attribute names; 774,847 placed | [world.md](09-map-data.md) |
| Roads | 63,808 nodes, 145,518 links, 1,546 junctions (369 signalised) | [world.md](09-map-data.md) |
| Navmesh | 128 x 128 m tiles, version `0x00010015`, vertex/index/edge/polygon lists | [world.md](09-map-data.md) |
| Pipeline cache | `PS\x00\x09`: 25,471 graphics PSOs, 2,693 compute, root-signature records, 128-bit shader hashes | [render-pipeline.md](06-shaders.md) |
| Skeleton | 0x50-byte bone record; header with bind matrices and parent indices | [animation.md](12-animation.md) |
| Model streams | UV2/UV3, skin weights/joints, tangent; LOD pointers at drawable `+0x50..+0x68` | [drawable-geometry.md](07-models.md) |
| Materials | texture-slot meanings, render buckets; DirectX normal maps; runtime vehicle paint | [assets.md](04-textures.md) |
| Collision | primitive types; 15-bit surface ids; 98.3% of area categorised | [phbound-collision.md](08-collision.md) |
| PSO graph | 30,683 records, 483 roots, `0x71717171` pointer marker | [pso-rbf-cxt.md](14-pso-rbf.md) |

## 2. Differences

| Topic | Theirs | Ours |
|---|---|---|
| TTDB 64 KiB tile mode | `SW_64KB_D` | `SW_64K_D` verified on 24/24 held-out 8-byte and 16-byte samples. |
| Vertex slot 12 (`0x26`) | RGBA8, unknown | UV0 on `levels.rpf` geometry - **open** |
| ETPF `d1` bits 3-9 | DXGI format (bit 10 a flag) | Seven-bit field confirmed and used by the rebuilt TTDB census. |
| RDS5 `b >> 20` | unknown | zero-padding count, **proven** |
| Position low u16 | unknown | low bytes of x and y, **proven** |
| AWC format chunk | codec byte at `0x13`, `0x00` = Opus | codec byte at `0x1C`: 0 PCM16, 2 float32, 5 XMA2, 11 Opus, **proven** by decoding |
| Placements | map-metadata entities | PSIN 64-byte scene records; both may hold |

## 3. Ours, absent from their notes

RDS5 padding rule; position low bytes; AWC codec ids (incl. XMA2, PCM16); Bink 2 (`KB2n`/`KB2j`); GXT; animation clip dictionaries; the
`shaders.rpf` XDAT/FSSM chain, gfx1013 and `COMPUTE_PGM_RSRC2`; PSIN documents
and scene placements; `music.dat`.

## Local follow-up

The map sweep verifies type-`0x7a` layouts and finds 2,590 MLO instances and
104 controlled direct drawable links. Position and Flags field hashes differ
from the community values. Their wider drawable link rate uses a different
corpus and join method.

The descriptor masks and 64 KiB equation are incorporated in the base
texture census.

The PSO cache remains unlocated in the tested archives. The XDAT fingerprint
grouping and VS_Clear/PS_Clear proof give a raster path in the meantime.

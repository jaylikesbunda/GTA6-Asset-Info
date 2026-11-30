# Drawable triangle geometry

How a `.#dr` drawable's triangles are stored, and the evidence that the stored
positions and the stored topology are both decoded.

Why it matters: every downstream consumer of the dump (mesh inspection, UV and
material work, collision/drawable matching, a future raster pass) needs the
triangle list. Until this track the drawables were metadata only - names, bounds,
materials, shader hashes - with `mesh_count = 0` everywhere.


---

## 1. Where the geometry hangs

A drawable body is a system part followed by a graphics part (the split is proven
as noted and reused here unchanged).
The record chain, all system-side:

```
dictionary +0x20 hashes / +0x30 model array  (counts at +0x28 / +0x38)
  model record (0x70 B)
    +0x20 f32[4] bounding sphere (centre xyz, radius)
    +0x30 f32[3] AABB min        +0x40 f32[3] AABB max
    +0x50 -> LOD list  (+0 count u16, +8 u64 -> model array)
      model group
        +0x08 -> geometry pointer array (u64 each)
        +0x10 u16 count, u16 capacity
        +0x18 -> AABB record array (0x20 B each; {f32[4] min, f32[4] max};
                 the set holds the group union plus the per-geometry AABBs, but
                 its order is not always the geometry order)
        +0x20 -> material index array (u16 each)
        geometry record (0x60 B)
          +0x08 -> VERTEX descriptor  (tag 9)
          +0x40 -> topology info record
                    +0x00 -> TOPOLOGY descriptor (tag 8)
                    +0x08 u16 meshlet count, u16 triangle count
                    +0x0c u32 (remap count << 8)
          +0x50 u32 vertex descriptor dwords, +0x54 u32 vertex encoding
```

Confidence: **proven** for `GEOMETRY_CHAIN` - 782/782 geometries across
`data.rpf`, `levels.rpf`, `packs.rpf` resolve both descriptors to buffers inside
the graphics part, and the geometry record's own copy of the vertex descriptor
size/encoding (`+0x50`/`+0x54`) matches the descriptor.

## 2. Vertex buffer

```layout
title: RSC8 drawable vertex buffer (graphics part, tag-9 descriptor)
size: 0x80 + n*stride
fields:
  - {at: 0x00, size: 4, type: u32le, name: slot_word[0..23], level: proven, note: "type = low byte, byte_offset = (word >> 8) * 2, element size = (type >> 4) * 2 (2->4 B, 4->8 B, 8->16 B); slot 0 is always the position: 0x4042 = type 0x42 @ 0x80"}
  - {at: 0x48, size: 24, type: "u32[6]", name: slots_18_to_23, level: observed, note: "zero in 782/782; highest slot index seen is 14"}
  - {at: 0x60, size: 12, type: "f32[3]", name: origin, level: proven, note: "written in the same lane order as the positions"}
  - {at: 0x6c, size: 4, type: u32le, name: axis_word, level: observed, note: "0 -> lanes are (z,y,x), 1 -> (z,x,y), 2 -> (x,y,z); 624 / 110 / 48 of 782"}
  - {at: 0x70, size: 12, type: "f32[3]", name: step, level: proven, note: "step * (2^bits - 1) equals the decoded extent on 743/782"}
  - {at: 0x7c, size: 4, type: f32le, name: four, level: unknown, note: "4.0f in 782/782"}
  - {at: 0x80, size: "n*stride", type: bytes, name: streams, level: proven, note: "the declared slots tile [0x80, len) exactly"}
```

Position element (slot 0, type `0x42`, 8 B) - **proven**:

```
lo = u16@+0, xh = u16@+2, yh = u16@+4, z = u16@+6
qx = (xh << 8) | (lo & 0xFF)     qy = (yh << 8) | (lo >> 8)     qz = z
p  = origin + step * q           then apply the axis word
```

Slot census over 782 geometries: slot 0 `0x42` (position) 782; slot 2 `0x21`/`0x27`
(normal) 781; slot 3 UV 400; slot 4 UV1 238; slot 12 `0x26` 415 (UV0 on the
`levels.rpf` population); skinning slots 5/6/8/11 on the 60 skinned ped
geometries. Strides 16-44.

## 3. Topology buffer

```layout
title: RSC8 drawable meshlet topology buffer (graphics part, tag-8 descriptor)
size: 12 + 16*m + 4*t + 2*r, padded to < 16 bytes
fields:
  - {at: 0x00, size: 2, type: u16le, name: magic, value: 0x8000, level: proven}
  - {at: 0x02, size: 2, type: u16le, name: meshlet_count, level: proven, note: "1..170 observed (bounded by the 11-bit meshlet tag in each triangle word)"}
  - {at: 0x04, size: 4, type: u32le, name: triangle_count, level: proven}
  - {at: 0x08, size: 4, type: u32le, name: remap_count, level: proven}
  - {at: 0x0c, size: "16*m", type: records, name: meshlet_table, level: proven, note: "+4 u32 = (triangle_start << 16) | remap_start; +8 is 0x007ff7fe/0x007ff7ff"}
  - {at: "0x0c+16*m", size: "4*t", type: u32le, name: triangles, level: proven, note: "3 x 7-bit local indices in bits 0..20, meshlet row index in bits 21..31"}
  - {at: "0x0c+16*m+4*t", size: "2*r", type: u16le, name: remap, level: proven, note: "local (per meshlet window) -> global vertex index"}
```

Decode: `local[k] = (w >> 7k) & 127`, global index = `remap[remap_start + local]`,
and the meshlet windows are `[start & 0xFFFF, next & 0xFFFF)` for remaps and
`[start >> 16, next >> 16)` for triangles.

Worked example (`data.rpf@0xa1c010` model 25, `0xd636580c`): topology descriptor
908 dwords = 3632 B, `12 + 16*6 + 4*658 + 2*444 = 3628` + 4 pad; 340 vertices,
658 triangles, 6 meshlets, 444 remap entries.

## 4. What the dump contains

782 geometries / 707 models / 169 drawables / 3 archives; 652,496 vertices,
467,554 triangles, 5,816 meshlets. `levels.rpf` 555 geometries (102 drawables),
`packs.rpf` 65 (61, of which 60 skinned), `data.rpf` 162 (6).

| gate | pass |
|---|---:|
| descriptor pair, topology structure, stored counts, meshlet ranges, index bounds, degeneracy, vertex tiling | 782 / 782 each |
| stored-normal agreement, median \|cos\| ≥ 0.5 | 780 / 781 (median 0.995, p05 0.887) |
| per-geometry AABB reproduced (order-independent) | 782 / 782 |
| axis word == best normal permutation | 702 / 781 |
| model-record AABB reproduced | 514 / 663 |

Tolerance on the AABB gate is `max(2 mm, 5e-5 × diagonal)`; the observed worst
relative error is 1.5e-5 of the object size.

Five meshes are exported as OBJ + PNG as proof artifacts (a food wrapper, two T1
chunks, a ped strip and a terrain patch). They are not redistributable content.

An independent bounds-only reader agrees byte-for-byte on the 76 geometries it
accepts. Its 120 rejections are the missing axis word (80), a hard-coded UV slot
(30), multi-geometry models (6), one extra 4-byte stream (3) and one
degenerate-triangle mesh (1). It was
conservative, not wrong.

## 5. Hypothesis ledger

| hypothesis | verdict |
|---|---|
| positions are 4 `u16` lanes, unsigned 24/24/16, `origin + step*q` | **proven** |
| signed 24/24/16 straight from the `u64` (the pre-2026-11-20 decode) | **rejected**: 0/171 geometries match their AABB |
| lane→axis comes from the `u32` at vertex header `+0x6c` | **observed**, 89.9 % - the model frame can differ |
| triangles are 7-bit local triples + meshlet row, remapped through a `u16` table | **proven** |
| triangles are a plain `u16`/`u32` index list | **rejected**: 0/135 and 0/4 geometries have all indices in range |
| normals are 10:10 octahedral (bits 0-19), tangent frame in 20-31 | **observed** - best of two packings, but the axis convention follows the normal stream, not the position stream |
| normals are `snorm16` pair or `10:10:10` xyz | **rejected** (median \|cos\| 0.66 / 0.76) |
| the geometry record has a `0x50`-byte header and 8-byte records | **rejected** - 12-byte meshlet header; see *Negative results* |

## 6. Negative results worth keeping

* **The old "no index stream" conclusion was a walk bug.** It followed only
  `geometry+0x40` (the topology buffer) and never `geometry+0x08` (the vertex
  buffer), and it read the 12-byte meshlet header as 0x50 bytes of something
  else. On the exact buffer that report used (`0xa1c010` model 25, 3632 B) the
  correct partition is `12 + 16*6 + 4*658 + 2*444 = 3628`; the number 444 that
  looked like a record count is the remap-table length.
* **An index-range test is not a gate.** Over 159 calibration geometries, 83 have
  at least one 3F-long `u16` window in the graphics half whose values are all
  below the vertex count. A range-only search can neither find nor reject an
  index buffer; the meshlet layout is identified by its byte partition and its
  three independent stored counts.
* **The model-record AABB is not the geometry AABB.** On 149/663 single-geometry
  models they differ: 112 are exactly a per-model uniform scale + translation
  (3 of them a clean 0.1×), 37 need a rotation as well. The per-geometry AABB
  array at `model_group+0x18` is the one that matches the mesh.

## 7. Open

:::open[What is vertex slot 1 (type 0x26, 4 bytes) on 712/782 geometries?]
It sits immediately after the normal stream on every non-skinned layout and is
not needed for positions or topology. Compare it against the tangent frame in
normal bits 20-31.
:::

:::open[Why does the model-record AABB disagree with the geometry AABB on 149/663 models?]
112 of the 149 are a uniform scale + translation (3 exactly 0.1×, one 5.585×); 37
need a rotation too. The model record holds no matrix, so the transform (if
stored) is elsewhere. Decide which AABB is authoritative at runtime by comparing
one 0.1× model against its collision bound or placement record.
:::

:::open[Which axis convention do stored normals use?]
The `+0x6c` word and the stored normals agree on 702/781 geometries. On the ped
family they differ by a y/z swap; the positions are correct either way. This is a
normal-stream question, not a geometry one.
:::

:::open[Is the layout universal?]
169 drawables sampled (≈6,000 `levels.rpf` drawable entries exist). Morph targets,
multi-LOD models and fragment-embedded drawables were not tested.
:::

## Related

- [Resources](03-resources.md)
- [Materials](22-materials.md)

## Community notes

The community notes agree on topology and most slots; they differ on slot 12 and the position low u16. See [community-notes.md](19-community-notes.md).

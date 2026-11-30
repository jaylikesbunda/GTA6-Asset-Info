# `phBound` collision bodies, BVH and packed vertices

The collision geometry of GTA VI: composite `phBound` bodies with 16-byte BVH
nodes and triangle records, and a **proven** 6-byte vertex block decoded as
signed i16 triples relative to each child’s box centre.

## What it is for

World collision lives in `levels.rpf` bodies, not in the drawable path and not
in `pack/*_bvh4.rpf` (which is a D3D12 ray-tracing BVH4 pack). A collision body
is a `phBound` composite:

* a 0x60-byte `Bounds` header at body `+0x10` (type 6 = composite);
* a pointer array of child bounds at `+0x70`;
* child transforms at `+0x78`, duplicated at `+0x80`;
* a child count/capacity block at `+0x98`;
* child `phBound` objects, each type 5, with their own 0x60-byte `Bounds`, a
  vertex block, a 16-byte polygon array, a per-triangle attribute array and a
  BVH summary.

GTA VI kept the GTA V `phBound` model but removed the 8-byte RSC7 vtable in
front of `Bounds`, so the base class starts at the object start. The body is
stored unencrypted and uncompressed inside the RSC8 body; the only outer layer
is the RPF9 zlib chain.

This page is a **decoded format**, not an open research track. The vertex block,
quantiser, polygon records, neighbour pointers and BVH ownership are determined
by the data alone. Only labels (material/room meanings, the `65534` choice) and
non-composite bound types remain open.

## Byte layout

All values little-endian; metres, Z-up. The composite header below is 0xA0
bytes. Child objects are separate pointed-to objects; they were 0x150 bytes
apart in every sample, but the decoder reads every field through its pointer and
does not assume that stride.

### Composite body

```layout
title: phBound composite body header
size: 0xA0 before child payloads
fields:
  - {at: 0x00, size: 8, type: u64le, name: zero, value: "0", level: proven}
  - {at: 0x08, size: 8, type: u64le, name: root_pointer, level: proven, note: "0x50000000 + body offset"}
  - {at: 0x10, size: 0x60, type: Bounds, name: parent_bounds, level: proven, note: "type 6 = composite in both documented tiles"}
  - {at: 0x70, size: 8, type: u64le, name: child_pointer_array, level: proven, note: "n x u64; each pointer resolves inside the body"}
  - {at: 0x78, size: 8, type: u64le, name: child_transforms, level: proven, note: "n x 64 bytes; identity in all samples"}
  - {at: 0x80, size: 8, type: u64le, name: child_transforms_duplicate, level: proven, note: "same pointer as +0x78"}
  - {at: 0x88, size: 8, type: u64le, name: auxiliary_block, level: unknown, note: "not needed for geometry"}
  - {at: 0x90, size: 8, type: u64le, name: zero_90, value: "0", level: observed}
  - {at: 0x98, size: 2, type: u16le, name: child_count, level: proven}
  - {at: 0x9A, size: 2, type: u16le, name: child_capacity, level: proven, note: "equals count in samples"}
  - {at: 0x9C, size: 2, type: u16le, name: constant_5, value: "5", level: observed}
  - {at: 0x9E, size: 2, type: u16le, name: zero_9e, value: "0", level: observed}
```

### `Bounds` - 0x60 bytes

The parent and every child use the same shape. The two bytes blocks at `0x3C`
and `0x4C` are present in `world-report.md` but omitted from the collision
report’s table; they are included here so no byte is a silent hole.

```layout
title: Bounds
size: 0x60
fields:
  - {at: 0x00, size: 1, type: u8, name: type, level: proven, note: "6 composite parent; 5 geometry child in all 28; 3 and 8 seen elsewhere"}
  - {at: 0x01, size: 1, type: u8, name: flags, value: "1", level: observed}
  - {at: 0x02, size: 2, type: u16le, name: part_index, value: "0", level: observed}
  - {at: 0x04, size: 4, type: f32le, name: sphere_radius, level: proven, note: "0.5 * |BoxMax-BoxMin| to < 0.01 %"}
  - {at: 0x08, size: 8, type: u64le, name: zero, value: "0", level: observed}
  - {at: 0x10, size: 12, type: "f32le[3]", name: box_max, level: proven, note: "world metres"}
  - {at: 0x1C, size: 4, type: f32le, name: margin, value: "0.005 in world tiles", level: proven}
  - {at: 0x20, size: 12, type: "f32le[3]", name: box_min, level: proven}
  - {at: 0x2C, size: 4, type: u32le, name: one, value: "1", level: observed}
  - {at: 0x30, size: 12, type: "f32le[3]", name: box_centre, level: proven}
  - {at: 0x3C, size: 4, type: "u8[4]", name: material_indices, level: unknown, note: "materialIndex / proceduralId / roomId+pedDensity / unkFlags per world-report; not needed for positions"}
  - {at: 0x40, size: 12, type: "f32le[3]", name: sphere_centre, level: observed}
  - {at: 0x4C, size: 4, type: "u8[4]", name: polygon_flags, level: unknown, note: "polyFlags / materialColorIndex / unk16 per world-report"}
  - {at: 0x50, size: 12, type: "f32le[3]", name: unknown_50, value: "1,1,1", level: unknown}
  - {at: 0x5C, size: 4, type: f32le, name: volume, level: observed}
```

`Bounds` is 0x60 bytes, not 0x68. The parent sits at body `+0x10..+0x70`, which
pins the span. `world-report.md`’s “0x68 bytes” is inconsistent with its own
field table and with the child placement; use 0x60.

### Child bound object

```layout
title: phBound geometry child
size: 0x150 in samples
fields:
  - {at: 0x00, size: 0x10, type: "u8[0x10]", name: pre_bounds, level: unknown, note: "no vtable in GTA VI; bytes not needed for geometry"}
  - {at: 0x10, size: 0x60, type: Bounds, name: child_bounds, level: proven, note: "type 5 in every child sampled"}
  - {at: 0x70, size: 0x14, type: "u8[0x14]", name: unknown_70, level: unknown}
  - {at: 0x84, size: 4, type: u32le, name: vertex_count_a, level: proven, note: "equals +0xD0 in every sample"}
  - {at: 0x88, size: 8, type: u64le, name: polygon_pointer, level: proven, note: "nt x 16 bytes"}
  - {at: 0x90, size: 12, type: "f32le[3]", name: step, level: proven, note: "(BoxMax - BoxMin) / 65534"}
  - {at: 0x9C, size: 4, type: f32le, name: margin_step, level: observed, note: "margin / 65534"}
  - {at: 0xA0, size: 12, type: "f32le[3]", name: centre, level: proven, note: "(BoxMax + BoxMin) / 2; quantisation origin"}
  - {at: 0xAC, size: 4, type: "u8[4]", name: unknown_ac, level: unknown}
  - {at: 0xB0, size: 8, type: u64le, name: vertex_pointer, level: proven, note: "THE BLOCK: nv x 6 bytes"}
  - {at: 0xB8, size: 0x18, type: "u8[0x18]", name: unknown_b8, level: unknown}
  - {at: 0xD0, size: 4, type: u32le, name: vertex_count_b, level: proven, note: "preferred; +0x84 is the fallback"}
  - {at: 0xD4, size: 4, type: u32le, name: triangle_count, level: proven}
  - {at: 0xD8, size: 4, type: u32le, name: constant_65536, value: "65536", level: observed}
  - {at: 0xDC, size: 4, type: u32le, name: zero_dc, value: "0", level: observed}
  - {at: 0xE0, size: 0x38, type: "u8[0x38]", name: unknown_e0, level: unknown}
  - {at: 0x118, size: 8, type: u64le, name: triangle_attributes, level: observed, note: "nt bytes; material/room indices, meaning open"}
  - {at: 0x120, size: 0x10, type: "u8[0x10]", name: unknown_120, level: unknown}
  - {at: 0x130, size: 8, type: u64le, name: summary_pointer, level: proven, note: "BVH summary block"}
  - {at: 0x138, size: 0x18, type: "u8[0x18]", name: unknown_138, level: unknown}
```

### Vertex record - 6 bytes

```layout
title: phBoundVertexVI
size: 6
fields:
  - {at: 0x00, size: 2, type: i16le, name: x, level: proven}
  - {at: 0x02, size: 2, type: i16le, name: y, level: proven}
  - {at: 0x04, size: 2, type: i16le, name: z, level: proven}
```

Dequantisation:

```text
step[axis]   = (BoxMax[axis] - BoxMin[axis]) / 65534.0     # stored at child+0x90
centre[axis] = (BoxMax[axis] + BoxMin[axis]) / 2.0          # stored at child+0xA0
world[axis]  = centre[axis] + int16(q[axis]) * step[axis]
```

The i16 form is literally true. The alternative `box_min + u16 * step` is the
same point set translated by half a box per vertex; it still lands inside the
AABB, which is why an “inside the box” test cannot reject it. The BVH test can,
and does.

### Polygon record - 16 bytes

```layout
title: phBoundPolygonVI
size: 16
fields:
  - {at: 0x00, size: 1, type: u8, name: attribute_0, level: unknown, note: "material/room/flag; 0xFF = none"}
  - {at: 0x01, size: 1, type: u8, name: attribute_1, level: unknown, note: "0xFF = none"}
  - {at: 0x02, size: 1, type: u8, name: attribute_2, level: unknown, note: "0xFF = none"}
  - {at: 0x03, size: 1, type: u8, name: zero, value: "0", level: proven}
  - {at: 0x04, size: 2, type: u16le, name: v0, level: proven, note: "local vertex index"}
  - {at: 0x06, size: 2, type: u16le, name: v1, level: proven}
  - {at: 0x08, size: 2, type: u16le, name: v2, level: proven}
  - {at: 0x0A, size: 2, type: u16le, name: n0, level: proven, note: "adjacent triangle index across (v0,v1); 0xFFFF = boundary"}
  - {at: 0x0C, size: 2, type: u16le, name: n1, level: proven, note: "across (v1,v2)"}
  - {at: 0x0E, size: 2, type: u16le, name: n2, level: proven, note: "across (v2,v0)"}
```

The neighbour field is a **triangle index**, not an edge id: shared edges carry
each other’s triangle index. The first four bytes are four attribute bytes in
the current model; `world-report.md` read them as `u16[2]` type/edge-count. Both
readings cover the same bytes. Geometry does not depend on which label wins;
the attribute labels remain open.

### BVH node - 16 bytes

```layout
title: phBoundBVHNodeVI
size: 16
fields:
  - {at: 0x00, size: 6, type: "i16le[3]", name: min, level: proven, note: "quantised against the CHILD box, unsigned semantics"}
  - {at: 0x06, size: 6, type: "i16le[3]", name: max, level: proven}
  - {at: 0x0C, size: 2, type: u16le, name: subtree_nodes, level: observed, note: "root equals total node count"}
  - {at: 0x0E, size: 2, type: u16le, name: triangle_count, level: proven, note: "this node owns that many CONSECUTIVE triangles; sum == polygon count exactly"}
```

Node dequantisation uses the **unsigned** form, unlike vertices:

```text
world = child.BoxMin + (q + 32768) / 65535 * (child.BoxMax - child.BoxMin)
```

The asymmetry is real and measured. Vertices use signed centre form; node boxes
use unsigned `+32768` form. Mixing them up produces a 37-75 m overshoot.

Triangle ownership: triangles are stored in node order, so node *i* owns
`triangle_count[i]` consecutive polygons starting at the running sum. The sum
equals the polygon count exactly in all 28 children; that is what makes the
strongest gate possible.

### BVH summary block

```layout
title: phBound BVH summary
size: 0x60
fields:
  - {at: 0x00, size: 12, type: "f32le[3]", name: box_min, level: observed}
  - {at: 0x0C, size: 4, type: f32le, name: one, value: "1.0", level: observed}
  - {at: 0x10, size: 12, type: "f32le[3]", name: box_max, level: observed}
  - {at: 0x1C, size: 4, type: f32le, name: margin, level: observed}
  - {at: 0x20, size: 12, type: "f32le[3]", name: centre, level: observed}
  - {at: 0x2C, size: 4, type: f32le, name: half_margin, level: observed, note: "margin / 2"}
  - {at: 0x30, size: 0x20, type: "u8[0x20]", name: unknown_30, level: unknown}
  - {at: 0x50, size: 8, type: u64le, name: bvh_pointer, level: proven, note: "node array"}
  - {at: 0x58, size: 4, type: u32le, name: node_count, level: proven}
  - {at: 0x5C, size: 4, type: u32le, name: node_count_2, level: observed, note: "equals +0x58"}
```

## Algorithm

```python
def decode_vertices(body, child):
    raw = body[child.vptr : child.vptr + child.nv * 6]
    q = np.frombuffer(raw, "<i2").reshape(child.nv, 3).astype(float)
    return child.centre + q * child.step          # world metres, Z-up

def decode_triangles(body, child):
    rec = np.frombuffer(body[child.pptr : child.pptr + child.nt * 16], "<u2")
    rec = rec.reshape(child.nt, 8)
    return rec[:, 2:5].astype(int), rec[:, 5:8]   # vertex idx, neighbour idx
```

Everything else is bookkeeping: read the child count at `+0x98`, follow the
pointer array at `+0x70`, and take `nv`, `nt`, `vptr`, `pptr`, `step` and
`centre` from each child. The two documented tiles differ in arrangement (tile A
child0 polygons at `0xb0`, child1 at `0x52b0`; tile B the reverse), so the
polygon pointer must be read per child. Hard-coding two children or one polygon
array silently produces garbage.

## What the dump contains

The validation set is nine bodies: the two documented tiles plus seven held-out
collision bodies from the same bounded `levels.rpf` window.

| Quantity | Value |
|---|---:|
| Bodies | 9 |
| Children | 28 |
| Vertices | 50,711 |
| Triangles | 77,959 |
| BVH nodes | 52,790 |

The two documented tiles:

| Tile | Entry | Body size | Children | Vertices | Triangles | BVH nodes |
|---|---|---:|---:|---:|---:|---:|
| A | `levels.rpf@0x8006dd010` | 85,968 B | 2 | 2,716 | 2,422 | 1,658 |
| B | `levels.rpf@0x803053010` | 582,768 B | 2 | 9,743 | 18,656 | 12,644 |

Held-out offsets: `0x800089010`, `0x8000e1010`, `0x8000f7010`, `0x800110010`,
`0x80013d010`, `0x800156010`, `0x800161010`.

Sizes land to the byte: tile A child1 `1379 * 6 = 0x2052` ends at `0x12052`,
with the next structure at `0x12060`; tile B child0 `4147 * 6 = 0x610E` ends at
`0x8E462`, with the body ending at `0x8E470` - **14 bytes of headroom**. A wrong
count or stride does not leave 14 bytes. A separate window census over 200
bodies at `levels.rpf@0x800000000 + 64 MiB` found 68 bodies with a `Bounds`
object, 139,804 BVH nodes and 187,824 triangle records; that is a census of
records present, not the validated 77,959. Tiles sit at X ≈ −4,500…−3,500,
Y ≈ 70…1,800, Z ≈ −1…37 m (GTA metres, Z-up), with 70-230 m extents.

## Validation gates

All of these hold for 28/28 children:

| Gate | Result |
|---|---|
| referenced index in range (`0 <= idx < nv`) | 77,959/77,959 triangles |
| vertices inside the child AABB | 100.00 % everywhere |
| triangle fully inside its owning BVH node AABB | 100.00 %; median overshoot 0.000 m |
| `sum(node.triangle_count) == polygonCount` | exact in all 28 |
| neighbour pointers in range, reciprocal, share exactly 2 vertices | 100.00 % |
| `count(0xFFFF)` equals boundary-edge count | exact (tile A child0 1262 = 1262; tile B child0 431 = 431) |
| degenerate triangles (area < 1e-9 m²) | 0 |
| NaNs / infinities | none |
| median edge length | 0.40-2.66 m (median of medians ≈ 1.60 m) |
| max edge length | ≤ 11.8 m (≤ 16 % of child diagonal) |
| i16 `x` monotonically non-decreasing | 1.0000 in all 28 |
| `extent/step` | 65533.44…65534.45 over 84 axes |
| shared edges have identical decoded endpoints | 0.000 m mismatch |

The decisive test is **BVH ownership**, not “inside the AABB”: the `u16` reading
also lands inside the child box for 100 % of vertices. Ownership uses
`node.triangle_count` to map triangles to nodes, and it drops to 0.00 % for every
wrong dequantisation tested.

## Rejected alternatives

Every layout below was implemented and measured, not merely argued. Numbers are
from `hypotheses.py` / `vertex-research.tsv`.

| Layout tested | Killed by |
|---|---|
| `u16` triple from `box_min` (`box_min + q*step`) | 0 % BVH ownership; median overshoot 37.2-75.0 m; mesh shifted half a box |
| `f32x3` at the vertex pointer | runs past the body; NaNs; no run fits |
| `f16x3` | NaN ratio > 50 %; extent mismatch |
| stride 8 (`i16x3` + pad) | overlaps the next structure or overruns; 21.20/30.31 m median edge; 0 % ownership |
| stride 12 | needs 16,044 B from `0x12060` with only 12,144 B left; impossible |
| packed 10:10:10 (4 B) | 38.44/37.28 m median edge; 0 % ownership |
| packed 11:11:10 (4 B) | 39.00/37.13 m median edge; 0 % ownership |
| stride 16 / 20 / 24 / 32 | needs 2-5× more bytes than exist in every sampled child |
| `i16` scaled by the **parent** box step | 37.70/46.55 % inside; 0 % ownership; mesh leaves the child box |
| cumulative / delta-coded `i16` | 38.31/37.80 m median edge; 0 % ownership |
| `y`/`z` swapped | 0.84 % / 0.01 % ownership (edge lengths cannot reject a reflection) |
| per-axis half-box shift, any single axis | 0 % ownership on all 7 non-identity masks |
| `step` recomputed as `extent/65535` or `/65536` | numerically indistinguishable below the 2 cm node tolerance; **not** used as a discriminator |

Two further negatives matter for tooling:

* the vertex block is not a separate resource: every child pointer is internal
  (`0x50000000 + offset`, offset < body size);
* the vertex blocks are not contiguous per child and may be ordered opposite to
  the child list (tile A child1 at `0x10000`, child0 at `0x12060`; tile B child0
  at `0x88330`, child1 at `0x80000`). Use `child.vptr` and `child.pptr`.

## Decoded vs open

| Item | State | Smallest next experiment |
|---|---|---|
| Vertex block (i16 triples, stride 6) | **proven** | none; 28/28 children |
| Quantiser (centre + per-axis step) | **proven** | none; use stored floats |
| Polygon indices and neighbour triangles | **proven** | none; 100 % reciprocity |
| BVH node boxes and ownership | **proven** | none; 77,959/77,959 |
| Child transforms | observed | They are identity in both tiles; a non-identity tile would test the composition |
| Polygon attribute bytes | **open** | Hand-label a small tile with known material/room data; test whether byte 0 is material, 1 procedural and 2 room |
| `nt`-byte array at `+0x118` | **open** | Compare with polygon attributes across the same child; test material vs room indexing |
| `65534` divisor | **open (cosmetic)** | Only matters if deriving `step`; the stored float is authoritative. Do not “fix” it |
| `+0x0C` BVH field name | **open (label)** | It behaves as subtree node count; the root equals the total |
| Padded child AABBs | **open** | Z extent is 0.44-1.00 of the box; compare composer output vs later edit |
| Non-composite bound types (props, type 3/8) | **open** | Run the same gates on a prop body; the vertex block is type 5-specific in this decode |

Nothing in the geometry path depends on the executable. The remaining labels do
not affect positions, indices, neighbours or BVH ownership.


## Open questions

:::open[What do the three polygon attribute bytes mean?]
They are exposed as three bytes plus a zero; `0xFF` reads as “none” and the
first record’s byte 0 is 3. Hand-label a tile with known material/room data and
test the GTA V reading: material, procedural, room. This is a label problem, not
a geometry problem.
:::

:::open[Why is the quantiser divisor 65534 rather than 65535 or 65536?]
The measured `extent/step` is 65533.44…65534.45 across 84 axes, consistent with
an i16 range of ±32767 that avoids `-32768`. The stored `step` float is
authoritative; only a tool that wants to derive `step` needs the rule. Do not
replace the stored value with a recomputed one.
:::

:::open[Is the `nt`-byte array at child +0x118 material or room indices?]
It is one byte per triangle and is not needed for positions. Compare it with the
polygon attribute bytes and with any room/material table in the parent body; a
hand-labelled interior tile is the smallest test.
:::

:::open[Does the same vertex model hold for non-composite bound types?]
The 28 validated children are all type 5 geometry bounds under type 6
composites. Props use type 3 and 8 elsewhere. Run the same 13 gates on a prop
body; if it fails, the vertex block is composite-specific and needs its own
decode.
:::

## Community notes

Primitive types and 15-bit surface ids are reported by the community notes; **sourced**. See [community-notes.md](19-community-notes.md).

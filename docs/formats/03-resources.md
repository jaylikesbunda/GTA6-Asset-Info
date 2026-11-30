# RSC8 resource envelope

The resource layer inside RPF9 bodies: paged zlib streams that inflate to a
`u64 0` + virtual-pointer body, with a family header at body `0x10` and a
packed asset-name dictionary at the root pointer.

## What it is for

“RSC8” is the project’s name for the GTA VI resource model, not an on-disk
magic. A literal `RSC8` string does **not** exist structurally anywhere in
`data.rpf`, `textures.rpf`, `shaders.rpf` or `anim.rpf`; the few hits in
`levels.rpf` are coincidental four-byte patterns inside high-entropy data. The
format keeps the RSC7 model - virtual pointers on `0x50000000` (system) and
`0x60000000` (graphics), 64 KiB pages, one DEFLATE stream per page - but changes
the envelope:

* resources live inside RPF9 bodies as bare zlib stream chains, not as a
  separate `RSC7`-magic file;
* the type magic moved from the envelope to **body offset `0x10`**;
* the 16-byte RSC7 envelope (magic, version, system/graphics flags) is gone;
* pointers are still 32-bit offsets added to the two fixed bases.

The resource body is how the project reaches drawables, fragments, textures,
PSIN/PSO, RBF0, `0DRP` world blocks and collision. Carving is independent of
the encrypted RPF9 TOC, which is why it works at all.

## Byte layout

Offsets are relative to the start of a **decompressed body** unless marked
“archive”. The enclosing RPF9 header and extent rules are on
[`rpf9.md`](01-rpf9.md); this page covers the entry stream and the body families.

### Entry stream in the RPF9 body

A compressed entry is a chain of raw zlib streams. The default join rule keeps
joining while the last stream filled a whole 64 KiB page; texture entries need
an extra “small first block” join because the system block is its own stream.

```layout
title: RSC8 compressed entry (RPF9 body)
size: variable
fields:
  - {at: "entry + 0x00", size: 2, type: "u8[2]", name: zlib_header, value: "78 DA (usually)", level: observed, note: "standard zlib; about 10,107 of 17,300 data.rpf entries begin at page+0x10 after 16 zero bytes"}
  - {at: "entry + 0x02", size: "stream - 2", type: "u8[]", name: deflate_payload, level: proven, note: "one stream per 64 KiB page; inflate with wbits=15"}
  - {at: "stream_end", size: "0..15", type: "u8[]", name: stream_padding, value: "zero", level: observed, note: "streams are normally separated by 0-15 zero bytes; a few entries carry up to 17 opaque bytes, hence the carver's 48-byte look-ahead"}
  - {at: "next_stream", size: "variable", type: "zlib stream", name: stream_chain, level: proven, note: "repeat until the last page is short or no zlib header follows"}
```

A **stored** entry is not zlib: it begins at the entry boundary with a 4-byte
magic (`PSIN`, `RBF0`, `GFX*`, `ADAT`, `SGD5`, `9FPR`, …) and runs to the next
entry boundary. The 16 zero bytes sometimes seen before an entry are a zeroed
per-page prologue, not a resource header: 10,107 of 17,300 `data.rpf` entries
are at `page + 0x10`, 2,252 at `page + 0x00`, and the rest share a page.

### Body header (all families)

```layout
title: RSC8 body header
size: 0x10 before the family header
fields:
  - {at: 0x00, size: 8, type: u64le, name: zero, value: "0", level: proven, note: "every resource in every archive"}
  - {at: 0x08, size: 8, type: u64le, name: root_pointer, level: proven, note: "0x50000000 + offset; must resolve inside the body; this is the carver's validity check"}
  - {at: 0x10, size: "variable", type: "family header", name: family, level: observed, note: "0DRP v122, zero for drawable/fragment, texture dictionary header, or a typed pointer table"}
```

Pointers use `0x50000000 + o` for the system block and `0x60000000 + o` for the
graphics block. For texture-style bodies `gfx_offset + system_size == body_offset`,
so the system/graphics split is exact when the carver joined the two streams.

### Family A - `0DRP`, version 122

`0DRP` is a **container block**, not a drawable marker: it is 10,745 of 17,300
`data.rpf` entries and 19,800 of 20,733 sampled `anim.rpf` entries. Small bodies
hold `0x20`/`0x21`/`0x22`/`0x23`-tagged float triples; large bodies (3-4 MB) are
nearly identical across archives. It never carries an asset name.

```layout
title: 0DRP v122 family header
size: 0x40 after the body header
fields:
  - {at: 0x10, size: 4, type: "char[4]", name: magic, value: "0DRP", level: proven, note: "30 44 52 50"}
  - {at: 0x14, size: 4, type: u32le, name: version, value: "122", level: proven, note: "all 10,745 data.rpf cases"}
  - {at: 0x18, size: 8, type: u64le, name: zero, value: "0", level: observed}
  - {at: 0x20, size: 8, type: u64le, name: block_count, level: unknown, note: "2, 3, 4 ... scales with content; equals the u32 pair at +0x48"}
  - {at: 0x28, size: 8, type: u64le, name: pointer_0, level: unknown, note: "resolves low in the body"}
  - {at: 0x30, size: 8, type: u64le, name: zero, value: "0", level: observed}
  - {at: 0x38, size: 8, type: u64le, name: pointer_1, level: unknown, note: "resolves low in the body"}
  - {at: 0x40, size: 8, type: u64le, name: pointer_2, level: unknown, note: "resolves low in the body"}
  - {at: 0x48, size: 4, type: u32le, name: block_count_repeat, level: observed, note: "equals +0x20 in every sample"}
  - {at: 0x4C, size: 4, type: u32le, name: block_count_repeat_2, level: observed, note: "equals +0x20 in every sample"}
  - {at: 0x50, size: "body_size - 0x50", type: "u8[]", name: payload, level: unknown, note: "map/nav/archetype-style records; payload schema not decoded"}
```

### Family B - drawable / fragment

Drawables (`.#dr`) and fragments (`.#ft`) have a zero family header. The root
dictionary is shared with textures; the model records add a quaternion and two
bbox corners.

```layout
title: Drawable/fragment family header
size: 0x38 before the record table
fields:
  - {at: 0x10, size: 8, type: u64le, name: zero, value: "0", level: observed}
  - {at: 0x18, size: 4, type: u32le, name: one, value: "1", level: observed}
  - {at: 0x1C, size: 4, type: u32le, name: zero, value: "0", level: observed}
  - {at: 0x20, size: 8, type: u64le, name: pointer_a, level: unknown, note: "resolves into the body"}
  - {at: 0x28, size: 4, type: u32le, name: four_a, value: "4", level: observed}
  - {at: 0x2C, size: 4, type: u32le, name: four_b, value: "4", level: observed}
  - {at: 0x30, size: 8, type: u64le, name: pointer_b, level: unknown, note: "resolves into the body"}
  - {at: 0x38, size: 4, type: u32le, name: four_c, value: "4", level: observed}
  - {at: 0x3C, size: 4, type: u32le, name: four_d, value: "4", level: observed}
  - {at: 0x40, size: 4, type: u32le, name: flags, level: unknown, note: "0x00000601, 0x00000105 observed"}
  - {at: 0x44, size: 4, type: u32le, name: size_count, level: unknown, note: "0x08000039, 0x1E00001D observed"}
  - {at: 0x48, size: "variable", type: "record[]", name: hash_offset_records, level: unknown, note: "repeating 8-byte {u32 hash, u32 offset}; offsets 0, 4, 8, 0xC ... in the sample; hash function not joaat of the embedded names"}
```

Model records in a drawable dictionary are 0x1D0 bytes per model copy in one
sample, with `f32[4]` quaternion at `+0x20`, bounds minimum at `+0x30` and
maximum at `+0x40`; a second sample variant starts four bytes earlier at
`+0x2C`/`+0x3C`. The parser scans the first 0x50 bytes and records the offset it
used. Material/shader field maps are repeating 58-record `{u32 hash, u32 flag}`
tables at `+0x40`; one hash, `0xfdd796cf`, resolves to `tintpaletteselector`.

### Texture dictionary and record

The dictionary header is the same 0x40 bytes; the records are 0x70 bytes.

```layout
title: RSC8 texture dictionary
size: 0x40 before the first record
fields:
  - {at: 0x00, size: 8, type: u64le, name: zero, value: "0", level: proven}
  - {at: 0x08, size: 8, type: u64le, name: name_dictionary_pointer, level: proven, note: "0x50000000 + offset"}
  - {at: 0x10, size: 8, type: u64le, name: zero, value: "0", level: observed}
  - {at: 0x18, size: 4, type: u32le, name: zero, value: "0", level: observed}
  - {at: 0x1C, size: 4, type: u32le, name: one, value: "1", level: observed}
  - {at: 0x20, size: 8, type: u64le, name: hash_array_pointer, level: observed, note: "sorted 32-bit name-hash array"}
  - {at: 0x28, size: 2, type: u16le, name: hash_count, level: observed}
  - {at: 0x2A, size: 2, type: u16le, name: hash_capacity, level: observed}
  - {at: 0x2C, size: 4, type: u32le, name: pad, value: "0", level: observed}
  - {at: 0x30, size: 8, type: u64le, name: texture_pointer_array, level: observed}
  - {at: 0x38, size: 2, type: u16le, name: texture_count, level: observed}
  - {at: 0x3A, size: 2, type: u16le, name: texture_capacity, level: observed}
  - {at: 0x3C, size: 4, type: u32le, name: pad2, value: "0", level: observed}
  - {at: 0x40, size: 0x70, type: "texture_record", name: first_record, level: observed}
```

```layout
title: RSC8 texture record (0x70)
size: 0x70
fields:
  - {at: 0x00, size: 8, type: u64le, name: zero, value: "0", level: observed}
  - {at: 0x08, size: 4, type: u32le, name: allocation_blocks, level: observed, note: "graphics bytes / block size"}
  - {at: 0x0C, size: 2, type: u16le, name: block_size, level: observed, note: "bytes per pixel or per 4x4 block"}
  - {at: 0x0E, size: 2, type: u16le, name: constant_8, value: "8", level: observed}
  - {at: 0x10, size: 4, type: u32le, name: flags, level: unknown, note: "0x980, 0x1380 observed"}
  - {at: 0x14, size: 4, type: u32le, name: zero, value: "0", level: observed}
  - {at: 0x18, size: 8, type: u64le, name: graphics_pointer, level: proven, note: "0x60000000 + graphics-part offset"}
  - {at: 0x20, size: 8, type: u64le, name: zero2, value: "0", level: observed}
  - {at: 0x28, size: 8, type: u64le, name: srv_aux_pointer, level: unknown, note: "SRV/aux block"}
  - {at: 0x30, size: 8, type: u64le, name: name_pointer, level: proven, note: "8-byte header + ASCII name"}
  - {at: 0x38, size: 2, type: u16le, name: width, level: proven}
  - {at: 0x3A, size: 2, type: u16le, name: height, level: proven}
  - {at: 0x3C, size: 2, type: u16le, name: depth_slices, level: proven, note: "1 for 2-D, 5 in ffx samples"}
  - {at: 0x3E, size: 1, type: u8, name: dimension, level: observed, note: "1 = 2-D"}
  - {at: 0x3F, size: 1, type: u8, name: sga_format, level: proven, note: "rage::sga::BufferFormat, not DXGI"}
  - {at: 0x40, size: 1, type: u8, name: tile_mode, value: "5", level: unknown, note: "5 in every parsed record; de-tiling unresolved"}
  - {at: 0x41, size: 1, type: u8, name: anti_alias, value: "0", level: observed}
  - {at: 0x42, size: 1, type: u8, name: mip_count, level: proven, note: "verified against mip-chain allocation gaps"}
  - {at: 0x43, size: 1, type: u8, name: unknown_43, value: "0", level: unknown}
  - {at: 0x44, size: 4, type: u32le, name: usage, level: unknown}
  - {at: 0x48, size: 8, type: u64le, name: tail_0, level: unknown, note: "SRV block begins at +0x50"}
  - {at: 0x50, size: 0x20, type: "u8[0x20]", name: srv_block, level: unknown, note: "descriptor-shaped; fields not decoded"}
```

### Name dictionary

The block at the body’s `+0x08` pointer is a packed zero-terminated string
dictionary. This is where `*.#dr`, `*.#ft` and texture names come from.

```layout
title: RSC8 name dictionary
size: variable
fields:
  - {at: 0x00, size: 8, type: u64le, name: zero, value: "0", level: proven}
  - {at: 0x08, size: 4, type: u32le, name: countish, value: "1 (usually)", level: observed}
  - {at: 0x0C, size: 4, type: u32le, name: one, value: "1", level: observed}
  - {at: 0x10, size: 8, type: u64le, name: zero2, value: "0", level: observed}
  - {at: 0x18, size: 8, type: u64le, name: zero_or_pointer, level: unknown, note: "sometimes a pointer array follows instead"}
  - {at: 0x20, size: "variable", type: "char[]", name: names, level: proven, note: "NUL-terminated names packed back to back"}
```

## What the dump contains

Every number below has a scope; they are not interchangeable.

### `data.rpf` - whole file, 481,544,304 B

31 archives, **17,300 entries**, 245.7 MB compressed → **879.0 MB**
decompressed. The type split is exhaustive for this archive:

| Type | Count | Compressed | Decompressed |
|---|---:|---:|---:|
| `0DRP` v122 | 10,745 | 90.4 MB | 275.9 MB |
| unclassified resource | 2,624 | 112.6 MB | 461.1 MB |
| PSO (`PSIN`) | 1,433 | 20.7 MB | 91.4 MB |
| RBF0 | 1,137 | 1.9 MB | 13.7 MB |
| drawable (`.#dr`) | 599 | 1.1 MB | 4.0 MB |
| fragment (`.#ft`) | 342 | 0.9 MB | 3.1 MB |
| anim | 304 | 0.8 MB | 2.7 MB |
| `GFX*` | 83 | 13.2 MB | 17.8 MB |
| texture | 2 | 2.7 MB | 8.1 MB |
| nested RPF9 | 31 | 1.2 MB | 1.2 MB |

Streams per entry: 1 → 16,440; 2 → 717; 3 → 41; 4 → 13; up to 12.

### `textures.rpf` - whole file, 192,585,024 B

15 archives (the outer header claims 22 files), **1,136 entries**, 139.4 MB →
**386.2 MB**. 1,104 entries have exactly two streams: a small system block and
the graphics/pixel block. The system block is 400 bytes (`0x190`) in 1,077
cases. 1,102 entries are classified as textures and every one has a name.

### `shaders.rpf` - whole file, 411,695,600 B

1 archive, 3 files, 2,142 name records. Entries are not ordinary zlib resource
chains: 9 zlib chains were still found inside, and 2 `SGD5` records carry
plaintext shader-variant tables. The full shader census and container layout
belong to [`shaders-xdat.md`](06-shaders.md); the short version is 26,503
DXBC wrappers, 26,698 native programs, all `XDAT`/`NOBC`.

### `anim.rpf` - first 512 MiB sample

4,407,626,384 B total; 35 archives (outer header claims 265 files), **20,733
entries**, 423.8 MB → **3.93 GB**. 19,800 are `0DRP` v122, 894 unclassified,
35 nested RPF9. Page sizes are mostly `0x20000`-`0x60000`; one sub-archive at
`0x00A34000` claims 16,384 files.

### `levels.rpf` - partial sample only

76,155,065,056 B; the outer header claims 2,078 files. The file is populated
well past 64 GiB, so it is not sparse pre-allocation. Three bounded windows:

| Window | Archives | Entries | Decompressed | Note |
|---|---:|---:|---:|---|
| `0x0 + 256 MiB` | 3 | 267 | 1.28 GB | 256 `0DRP`, pages up to 5 MiB |
| `0x800000000 + 64 MiB` | 0 | 168 | 57.8 MB | drawables, `n01_w09_02_waterveg.#dr` |
| `0x1000000000 + 64 MiB` | 5 | 102 | 103.9 MB | mixed, 3 `0DRP` |

### Names and formats

A regex pass over all carved `data.rpf` bodies counts **1,270 `.#dr`** and
**608 `.#ft`** occurrences. `format-unlocks.md`’s independent graph records
1,270 drawable and 605 fragment name tokens; the 3-token difference is a scope
difference between the regex and the graph, not a different corpus.

Format census over **316 texture records from 60 archive entries in the first
128 MiB of `textures.rpf`**: BC7 99, BC3 59, BC1 39, BC7-SRGB 33, RGBA8-SRGB 22,
BC1-SRGB 18, BC5 10, BC4 8, BGRA8 5, R8 4, BC6H 4, A8 3, BC3-SRGB 2, RGBA8 2,
R16F 2, RGBA16F 2, R8G8 1, BC2 1, R32F 1, R16 1. That is 316/316 classified.

## Decoded vs open

| Layer | State | Evidence / smallest decisive next experiment |
|---|---|---|
| RPF9 header, nesting, entry carving | decoded | 31 `data.rpf` archives; exact 1,115-entry sub-archive; 13,861/14,208 byte-exact offsets shared with the Rust carver |
| Stream chaining, 64 KiB pages | proven for `data.rpf` | exact reproduction of the TOC-known 1,115-entry sub-archive |
| Body header and pointer bases | proven | every body has `u64 0` and a resolving `0x50000000` pointer |
| Name dictionary | proven | names recovered from every sampled drawable/texture; exact packed strings |
| Texture metadata (dims, mips, format, depth) | proven | 22 sample records + 95 archive records; mip gaps exact to the byte |
| Texture formats | proven for listed codes | independent BC3 DDS decode: 0 differing bytes of 1,048,576 |
| Texture tile mode 5 | **open** | Test Xbox 4 KiB/64 KiB block swizzles against a known-content 2048×2048 page; score by smoothness and require a clean image, not a lower score alone |
| Drawable/fragment metadata | observed | 6 drawables, 159 boxes; material field maps and fragment roots |
| Drawable triangle geometry | **decoded** | 782/782 geometries across `data.rpf`/`levels.rpf`/`packs.rpf`: tag-9 vertex descriptor + tag-8 meshlet topology; per-geometry AABB reproduced to 1.5e-5 relative; see [research/drawable-geometry.md](07-models.md) |
| `0DRP` payload schema | **partial** | 10,745 `data.rpf` entries; in `anim.rpf`, `0DRP` v122 is cutscene metadata with a self-describing class registry (5 classes, 415 field hashes). See [research/animation.md](12-animation.md) |
| 2,624 unclassified `data.rpf` resources | **open** | Classify by inflating and testing the body header; 461.1 MB is the largest unnamed pool |
| `.#dr` / `.#ft` literal `#` | inferred | Two suffixes only; the mapping to `.ydr`/`.yft` is inferred, not proven |
| Drawable `+0x48` hash function | unknown | Test the same 64-bit families used for the RPF9 name table; a known name/hash pair is required |

**Do not conflate this with collision geometry.** The `phBound` vertex block is
a different body family (`zero-ptr`, type 6 composite) in `levels.rpf`, and it
is **proven**: signed i16 triples, stride 6, child box centre + per-axis step,
28/28 children, 77,959 triangles. See
[`phbound-collision.md`](08-collision.md). RSC8 drawable vertex buffers are
decoded by a separate path (below); the collision proof does not transfer.

**Scope note on geometry (2026-11-22).** The drawable geometry track follows
**both** descriptors: the tag-9 vertex descriptor at `geometry+0x08` and the
tag-8 meshlet topology at `geometry+0x40`. It decodes **782 geometries / 707
models / 169 drawables** across `data.rpf`, `levels.rpf` and `packs.rpf`
(652,496 vertices, 467,554 triangles), with **782/782** structural, index-range,
degeneracy and per-geometry-AABB gates. A bounds-only reader remains conservative: it ignores the axis word and compares
to the model AABB, so its lower count is a gate, not a layout limit. See
[models](07-models.md).


## Open questions

:::open[What is texture tile mode 5?]
Every parsed record stores 5 at `+0x40`; small and solid textures read linearly,
large detailed ones band with vertical seams at 512-pixel boundaries. The next
test is a known-content 2048×2048 page against documented Xbox 4 KiB/64 KiB
block swizzles, scored on image content rather than neighbour-difference alone.
:::

:::open[Which AABB governs at runtime?]
The per-geometry AABB is reproduced exactly by the decoded vertices, but the
model-record AABB disagrees on 149/663 single-geometry models (112 are a uniform
scale + translation, 37 need a rotation too). The next test compares
`data.rpf@0xa1c010` model 4 (geometry AABB exactly 10× the model AABB) against
its collision bound or placement record.
:::

:::open[What is inside a `0DRP` v122 body?]
In `anim.rpf` it is cutscene metadata: a self-describing class registry, a type
table of 32-byte records, an instance table of 16-byte records, and field names
hashed with case-sensitive Jenkins one-at-a-time (74/415 resolve to scene terms).
The same container appears in `navmeshes.rpf` with a different four-class schema,
so `0DRP` is generic. The `data.rpf` schema and the remaining field hashes are
open. See [research/animation.md](12-animation.md).
:::

:::open[What is the drawable +0x48 hash function?]
The 8-byte records map a 32-bit hash to a small sub-block offset; the hashes are
not joaat of the embedded names. One known name/hash pair is enough to test the
64-bit and 32-bit families against the record table.
:::

:::open[Is the `#` in `.#dr` / `.#ft` literal?]
Only two suffixes occur in 1,878 names. The mapping to GTA V `.ydr`/`.yft` is
inferred from the `y` → `#` substitution. A name from an independent manifest or
a debug build would settle whether the shipped asset spelling uses `#`.
:::

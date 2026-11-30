# PSIN/PSO, RBF0 and the CXT label

The two self-describing typed-data families that actually exist in the dump -
big-endian `PSIN`/PSO schema documents and the `RBF0` element tree - plus the
`CXT` name that the index carries but the corpus does not attest.

## What it is for

RAGE data files come in three broad shapes:

* **Fixed-layout resources** (drawable, texture, collision) - parsed by
  structure, not by a schema.
* **Self-describing typed documents** - a container carries its own structure
  and field definitions, so records can be decoded without the executable.
  `PSIN`/PSO and `RBF0` are this shape.
* **Text/y XML metadata** - `META` roots such as `CMissions`, parsed by tag and
  attribute.

This page covers the second shape and audits the third label. The distinction
matters because it determines what can be recovered without the EXE: PSO/RBF
records carry exact field names only where a public name dictionary overlaps
GTA VI’s renamed schema; `META` XML is self-naming but only covers the roots
that ship as XML.

`PSIN` is also called “PSO” in the reports. It is a **data/schema container**,
not shader bytecode. `shaders.rpf` is a separate format (see
[`shaders-xdat.md`](06-shaders.md)); `rsc8-report.md`’s phrase “shader / PSO
blob” for `PSIN` reflects the old ambiguity, not two payload kinds.

## Byte layout

`PSIN` chunks are big-endian at the container level. The modern schema (`LSCH`)
is little-endian; the legacy schema (`PMAP`/`PSCH`) is big-endian. This mixed
endianness is a frequent source of wrong reads.

### Chunk container

```layout
title: PSIN chunk container
size: variable
fields:
  - {at: 0x00, size: 4, type: "char[4]", name: ident, level: proven, note: "PSIN, LSCH, LENM, LSNS, LGID, LRSC or CHKS"}
  - {at: 0x04, size: 4, type: u32be, name: chunk_length, level: proven, note: "includes the 8-byte header; chunk ends at offset + length"}
  - {at: 0x08, size: "chunk_length - 8", type: "u8[]", name: payload, level: observed, note: "section-specific"}
```

Canonical order is `PSIN`, `LSCH`, `LENM`, `LSNS`, `LGID`, `LRSC`, `CHKS`.
Missing trailing sections are legal; 81 modern files end at `LENM`. Section
order was verified as a subsequence of the canonical order, not an exact match.

### `PSIN` payload and block table

Two layouts occur. The version word is read only for `v22`; for the `nopool`
layout the first `u32` is the first block tag, not a version.

```layout
title: PSIN payload
size: variable
fields:
  - {at: 0x00, size: 4, type: u32le, name: version_or_tag, level: proven, note: "22 in v22; otherwise the first block tag (1, 16, 33, 256, 261 or a structure hash)"}
  - {at: 0x04, size: 4, type: u32le, name: pool_size, level: observed, note: "v22 only; the nopool layout has no pool"}
  - {at: "0x08 or 0x00", size: "variable", type: "block_table", name: table, level: proven, note: "AA*8 optional sentinel + (u32 tag, u32 size); 70*8 terminator; see below"}
  - {at: "after pool", size: "0..15", type: "u8[]", name: alignment_padding, value: "zero", level: proven, note: "blocks start 16-byte aligned"}
  - {at: "aligned", size: "sum(block sizes + padding)", type: "block[]", name: blocks, level: proven, note: "each block's size comes from the table; blocks are 16-byte aligned"}
```

Block-table entry:

```layout
title: PSIN block-table entry
size: 8 (plus optional 8-byte sentinel)
fields:
  - {at: "-8", size: 8, type: "u8[8]", name: sentinel, value: "AA AA AA AA AA AA AA AA", level: observed, note: "optional before an entry"}
  - {at: 0x00, size: 4, type: u32le, name: tag, level: proven, note: "structure-name hash or primitive/type code"}
  - {at: 0x04, size: 4, type: u32le, name: size, level: proven}
  - {at: "entry + 8", size: 8, type: "u8[8]", name: terminator, value: "70 70 70 70 70 70 70 70", level: proven, note: "table terminator"}
```

### `LSCH` structure registry (modern)

```layout
title: LSCH structure header
size: 32
fields:
  - {at: 0x00, size: 4, type: u32le, name: name_hash, level: proven, note: "case-sensitive Jenkins one-at-a-time"}
  - {at: 0x04, size: 4, type: u32le, name: definition_hash, level: proven}
  - {at: 0x08, size: 2, type: u16le, name: flags, level: observed, note: "0x0300, 0x0400, 0x0200, 0x020c"}
  - {at: 0x0A, size: 6, type: "u8[6]", name: zero, value: "0", level: proven}
  - {at: 0x10, size: 8, type: u64le, name: pool_sentinel, value: "0xAAAAAAAAAAAAAAAA", level: proven}
  - {at: 0x18, size: 4, type: u32le, name: byte_size, level: proven}
  - {at: 0x1C, size: 2, type: u16le, name: unknown_1c, value: "0", level: unknown}
  - {at: 0x1E, size: 2, type: u16le, name: field_count, level: proven}
```

Field entry:

```layout
title: LSCH field entry
size: 16
fields:
  - {at: 0x00, size: 4, type: u32le, name: field_name_hash, level: proven}
  - {at: 0x04, size: 4, type: u32le, name: byte_offset, level: proven, note: "within the structure"}
  - {at: 0x08, size: 4, type: u32le, name: type_word, level: proven, note: "type = low 8 bits; flags = next 8; count = high 16"}
  - {at: 0x0C, size: 4, type: u32le, name: reference, level: observed, note: "structure/enum hash or packed sub-counts"}
```

A field named `0x00000100` is a **variant marker**; it carries the element
type/reference for the field that follows. Synthetic anonymous structures are
also named `0x00000100`, `0x00000101`, … and are valid block tags.

Field names are hashed case-sensitively. The two hash domains must stay
separate:

* **Jenkins one-at-a-time, case-sensitive** for META/PSO schema names
  (`jenkins("Name") = 0xACEC22BE`, `jenkins("Map") = 0xAC3D4FAD`);
* **joaat, lowercase** for asset/entity names (`joaat("akane") = 0x8777EE43`).

### `LENM` enum registry

```layout
title: LENM enum header
size: 32
fields:
  - {at: 0x00, size: 4, type: u32le, name: name_hash, level: proven}
  - {at: 0x04, size: 4, type: u32le, name: definition_hash, level: proven}
  - {at: 0x08, size: 8, type: u64le, name: unknown_08, level: unknown}
  - {at: 0x10, size: 4, type: u32le, name: value_count, level: proven}
  - {at: 0x14, size: 12, type: "u8[12]", name: unknown_14, level: unknown}
  - {at: 0x20, size: "16 * value_count", type: "enum_value[]", name: values, level: observed, note: "u32 value at +0; 12 unknown bytes follow (stride 16)"}
```

### Array descriptor and strides

A 16-byte array/string descriptor is reused across the schema:

```layout
title: PSIN array/string descriptor
size: 16
fields:
  - {at: 0x00, size: 2, type: u16le, name: block_id, level: proven, note: "1-based index into the block table"}
  - {at: 0x02, size: 2, type: u16le, name: offset_raw, level: proven, note: "byte_offset = offset_raw >> 4"}
  - {at: 0x04, size: 4, type: u32le, name: flags, level: observed}
  - {at: 0x08, size: 2, type: u16le, name: count, level: proven}
  - {at: 0x0A, size: 2, type: u16le, name: capacity, level: proven}
  - {at: 0x0C, size: 4, type: u32le, name: unused, level: unknown}
```

The 8-byte form used by `0x42` string fields carries block id, offset, count and
capacity without the flag/unused words. Offsets are 16-byte aligned; the low
four bits are flags/zero. Primitive block strides are recovered from the
descriptors’ exact back-to-back packing. Example: the `1cb30000.pso` weather
string table stores `0x0090` → byte 9 → `DefaultBarrierArm`, and `0x1b0` →
byte 27 → `DefaultGarage`. The weather hashes live in a `0x4a` block at 4-byte
stride; the `0x21` block likewise resolves to 4-byte floats even though the raw
tag could also fit 12-byte vectors.

Type codes are the GTA V META enum where shared. Common proven sizes:

| Code | Meaning | Size | Confidence |
|---|---|---:|---|
| `0x01` | bool | 1 | proven |
| `0x10` / `0x11` | s8 / u8 | 1 | proven |
| `0x12` / `0x13` | s16 / u16 | 2 | proven |
| `0x14` / `0x15` | s32 / u32 | 4 | proven |
| `0x21` | float | 4 | proven |
| `0x4a` | 32-bit hash | 4 | proven |
| `0x52` | array descriptor | 16 | proven |
| `0x05` | inline variant marker | 0 | proven |
| `0x16` / `0x4f` | u64 | 8 | observed |
| `0x31` / `0x33` | vec3 / vec4 | 12 / 16 | observed |
| `0x35` / `0x36` | mat3x4 / mat4x4 | 48 / 64 | observed |
| `0x40` / `0x42` / `0x44` | char/string descriptor | 16 / 8 / 16 | observed |
| `0x60`-`0x65` | enum/flags | 1, 2, 4 or 8 | observed |
| `0x68`, `0x71` | unknown 24-byte value | 24 | observed |
| `0x73`, `0x75`-`0x77` | unknown 16-byte value | 16 | observed |
| `0x08`, `0x0c`, `0x17` | unknown 8-byte value | 8 | unknown |

The full 44-code table is in the RAGE schema notes, section 3.3.

### `RBF0` element tree

RBF0 is a flat record stream with a descriptor table. Two variants occur; the
difference is scalar width, not record grammar.

```layout
title: RBF0 file
size: variable
fields:
  - {at: 0x00, size: 4, type: "char[4]", name: magic, value: "RBF0", level: proven}
  - {at: 0x04, size: 0 or 4, type: "u8[4]", name: v1_marker, value: "FB FF 01 00", level: observed, note: "absent in v0; when present the version word is 1 and scalars are 64-bit"}
  - {at: "0x04 or 0x08", size: "variable", type: "record[]", name: records, level: proven, note: "ends exactly at EOF"}
```

```layout
title: RBF0 record
size: variable
fields:
  - {at: 0x00, size: 1, type: u8, name: descriptor_index, level: proven, note: "== current descriptor count introduces a new descriptor; 0xFD/0xFF are special"}
  - {at: 0x01, size: 1, type: u8, name: type, level: proven, note: "0x00 open, 0x10 scalar, 0x20 true, 0x30 false, 0x40 scalar, 0x50 3 scalars, 0x60 string, 0xFD/0xFF specials"}
  - {at: 0x02, size: "variable", type: "payload", name: payload, level: proven, note: "see type rules"}
```

Type rules:

| Type | Payload |
|---:|---|
| `0x00` | `u16 x1`, `u16 x2`, `u16 attribute_count`; opens an element |
| `0x10` | `u32` in v0, `u64` in v1 |
| `0x20` / `0x30` | true / false, no payload |
| `0x40` | `f32` in v0, `f64` in v1 |
| `0x50` | three scalars, 32- or 64-bit by variant |
| `0x60` | `u16 length` + ASCII |
| `0xFD 0xFF` | `u32 length` + bytes |
| `0xFF 0xFF` | close element |

Validation is exact: **1,137 / 1,137** RBF0 files in the working set close at
their final byte with no warnings. The progress dataset `12010000.bin`
(2,372,401 B) has 50 descriptors and a tree rooted at `uiProgressDataset`.

## What the dump contains

The typed corpus is `data-out`: 14,208 carved files, including 1,432 `.pso`,
1,137 `RBF0`, 8,799 `.rsc` and 3,977 `.bin`. Those categories **do not sum** to
14,208 (they sum to 15,345), so they are not mutually exclusive file
classifications; treat them as overlapping scans, not a partition.

### PSO

| Family | Files | Blocks | Structure definitions | Enums | Records |
|---|---:|---:|---:|---:|---:|
| Modern `PSIN/LSCH/LENM/LSNS/LGID/LRSC/CHKS` | 1,376 | 22,064 | 4,063 unique (48,730 occurrences) | 106 | typed per block |
| Legacy `PSIN/PMAP/PSCH/PSIG/STNS/CHKS` | 56 | 308 | 739 (118 unique) | 172 (43 unique) | 12,289 |
| **Total** | **1,432** | - | - | - | - |

All 1,432 parse with **0 failures**. Modern files are little-endian; legacy
`PMAP`/`PSCH` are big-endian. A PMAP offset is relative to the PSIN payload; the
block tag is the structure-name hash. Legacy PSCH structure records are
`u32 type/count/unk`, `u32 byte_size`, `u32 unknown`, then 12-byte fields:

```text
u32 name_hash, u8 type, u8 unknown, u16 byte_offset, u32 reference_key
```

Legacy type codes follow CodeWalker’s `PsoDataType`: 0 bool, 1 s8, 2 u8,
3 s16, 4 u16, 5 s32, 6 u32, 7 f32, 8 vec2, 9 vec3, 10 vec4, 11 string/pointer,
12 structure, 13 array, 14 enum, 15 flags, 16 map, 20/21 alternate vec3/vec4,
30 half-float, 32 u64. Primitive fields decode; array/map/pointer semantics are
exposed raw, not guessed.

The `LSNS` chunk is a 12-byte header (`count`, flags `0x0101`, reserved,
declared size) followed by a 16-byte plaintext prologue and opaque data.
Entropy reaches **7.998 bits/byte**; 117 files declare a shorter size than the
chunk carries (8-1,248 extra bytes). It is treated as **unknown** and never
guessed.

### RBF0 and META XML

RBF0 is proven end-to-end (1,137/1,137 exact). META XML supplies exact field
names for the roots that ship as XML; it is the third self-describing family
actually present in the corpus:

| Root | Count | Use |
|---|---:|---|
| `CMissions` | 145 missions | mission IDs, indices, description/texture keys |
| `CVehiclePerformanceMaps` | 251 models | top speed, acceleration, braking, turn radius, g-force |
| `CVehicleBaseRatingsAndEstimatesMap` | 252 models | road/off-road estimates and ratings |
| `CPedInventoryLoadOutManager` | 1,248 items (1,112 weapon entries) | load-out names and specs |
| `CPedComponentSetManager` | 15 sets | human ped component sets |
| `CVehicleBoneOffsetsArray` | 68,575 rows | bone names, vehicle names, attach bones |
| `CVehiclePoints` | 32 files | boarding points, props, mod definitions |

### Typed exports

| Dataset | Records | Notes |
|---|---:|---|
| `vehicles` | 583 | 543 progress + 40 PSO-only; 233 with performance, 169 with ratings, 299 with display names |
| `vehicle-table` | 1,097 | `1c35b000.pso` block `0x90779A14`; 293 name hashes resolve, 108 class hashes |
| `weapons` | 192 | progress/XML; 65 display names; only 1 explicit load-out match |
| `missions` | 147 | 145 `CMissions` + 2 progress-only; 97 overlap |
| `peds` | 286 | 255 animals, 15 component sets, 16 body shapes; 188 display names |
| `archetypes` | 418 | 26 door pairs + 21 named door archetypes + 371 unnamed 384-byte placements |
| `weather` | 181 | `1cb30000.pso` presets with four typed arrays each |
| `scenarios` | 25 | `1c062000.pso` layout paths |
| `radio` | 78 / 802 / 863 | stations / tracks / artists from `gta6.db` |

Name resolution is deliberately reported as a low number, not hidden:
**46,948 / 253,059 = 18.6 %** of field occurrences resolve;
**313 / 14,635 = 2.1 %** of unique field hashes resolve; **2 / 4,063** structure
names resolve. That asymmetry is expected: a handful of names (`Name`,
`ModelName`, `TuningName`, `Flags`, `Key`, `Item`) occur in many structures,
while most GTA VI-specific names are absent from public dictionaries.

## The CXT question

The wiki index names this page “Typed PSO/RBF/CXT schema documents”. **CXT is not
attested in this dump.**

* No file with a `.cxt` extension exists in the package or the extracted
  corpus.
* No `CXT` magic, section, parser, sample or report section exists; a literal
  search returns only the inventory line (`rage-schema - PSO/RBF/CXT typed
  export`).
* A schema reader parses `PSIN`/PSO, legacy PSO, `RBF0`, RSC8 bodies and
  META XML. It has no CXT reader.

There is therefore **no byte layout to write**; inventing one would violate the
evidence rule. Possible readings, all unproven:

1. CXT is an internal name for a family not present in this build (a cutscene,
   context or compressed-XML table);
2. CXT is a typo or shorthand for the META XML family that *is* present, or for
   another `PSIN` chunk not separated from the seven observed idents.

The smallest decisive experiment is a full package scan for a `CXT` magic and a
`.cxt` extension; if both fail, change the index row to “PSO/RBF/META XML” and
remove CXT from the format list. No claim is made until then.

## Decoded vs open

| Item | State | Smallest next experiment |
|---|---|---|
| PSIN chunk container | proven | 1,432/1,432 typed PSOs parse; the RSC8 carver counts 1,433 `PSIN` payloads (one is not a valid PSO or is duplicated) |
| v22 vs nopool payload | proven | 81 modern files end at `LENM`; first word is a tag in nopool |
| Block table and 16-byte block alignment | proven | all decoded blocks |
| LSCH structure/field layout | proven | field offsets and struct sizes cover every definition |
| Type registry | proven for common codes, observed for the rest | one new field with a known type word would extend the table |
| Array descriptors and primitive strides | proven | exact back-to-back packing; weather strings hand-decoded |
| Modern typed records | observed | typed values; field semantics inferred where names are absent |
| Legacy PSO primitives | observed | 56 files, 12,289 records; arrays/maps raw |
| RBF0 grammar | **proven** | 1,137/1,137 exact end-of-stream |
| LSNS payload | **open** | 7.998 bits/byte, 16-byte prologue; test a matched pair with one changed typed field |
| GTA VI field names | **open / limited** | 2.1 % unique-hash coverage; a public or PDB-derived name list is the only route |
| Legacy array/map/pointer semantics | **open** | Follow a PMAP reference on a small legacy file and verify the target inside the PSIN payload |
| CXT | **unknown / unattested** | Full package scan for `CXT` magic or `.cxt`; otherwise remove the label |
| META XML roots | proven for named roots | 145 missions, 251 performance, 252 ratings, 1,248 load-outs |


## Open questions

:::open[What is CXT?]
The index names it but no `.cxt` file, `CXT` magic, parser or sample exists.
Scan the full package for both; if absent, change the index row to
“PSO/RBF/META XML” rather than keeping an unattested format.
:::

:::open[What is the LSNS payload?]
It is 7.998 bits/byte with a 12-byte header and a 16-byte plaintext prologue;
117 files carry 8-1,248 bytes more than their declared size. The next test is a
matched pair with one changed typed field; a stable fingerprint delta on a
held-out schema family would distinguish an envelope from encryption.
:::

:::open[Can more GTA VI field names be resolved?]
Only 2.1 % of unique field hashes and 2 / 4,063 structure names resolve. A
PDB-derived `rmcDrawable`/`sga`/gameplay schema, or a debug build’s name table,
is the only route. More corpus statistics will not create names.
:::

:::open[Do legacy PMAP/PSCH array and map references resolve?]
The 56 legacy files decode primitive fields but expose array/map/pointer
semantics raw. Follow one PMAP reference on a small file and require the target
to land inside the PSIN payload; then extend to all 308 blocks.
:::

:::open[Is the 1,097-row vehicle table complete?]
`1c35b000.pso` block `0x90779A14` has 1,097 rows × 72 bytes; 293 name hashes and
108 class hashes resolve, 804 name hashes remain numeric. One externally named
vehicle row would test whether the unresolved hashes are a different hash
domain or simply absent names.
:::

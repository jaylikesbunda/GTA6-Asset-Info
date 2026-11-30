# PSIN documents and LSNS tables

Purpose: the `PSIN` container used by GTA VI script/data documents, its schema
and record blocks, and the `LSNS` fingerprint table that accompanies it.

Status: **live**. Container, schema and record arrays are decoded. There is no
proven bytecode. `LSNS` framing is decoded; its 128-bit fingerprint function is
not.

> **Correction (2026-11-22).** The second generation is **unversioned**, not
> "v265": it has no version word and no pool, and `+0x08` is the first block tag
> (`0x109` in 129 of 2,309 files). It has **103** layouts and **473,870**
> schema-typed records (838,284 by the old fallback definition). Current source:
> [`../research/psin-vm.md`](13-scripts.md).

## 1. What it is for

`PSIN` is the GTA VI evolution of RAGE's PSO/meta container: a schema-driven
**data document**, not a program. The documents describe scene and mission
setup - named items with positions, headings, flags, camera data, persistent
characters, interiors and shops - plus typed records for placements, vehicle
models and configuration. The engine loads a document by id, reads its schema,
and projects the fixed-stride record arrays into runtime objects.

Two generations ship in this build:

* **v22** in `script.rpf` (1,012 files): a 64-bit name pool, four block tags,
  3-4 schema structures, 92,608 records.
* **unversioned** in `pack/story000/story000_script.rpf` (2,309 files): no pool, 72
  block tags, up to 49 blocks and 103 layouts, 473,870 schema-typed records
  (838,284 by the old fallback definition).

Both are documents. Neither has an opcode alphabet, a code page, a native table
or an entry point. **[proven]** for the tagged blocks; the negative is
consistent across 92,608 + 473,870 typed records.

## 2. Corpus

| quantity | v22 (`script.rpf`) | unversioned (`story000_script.rpf`) |
|---|---:|---:|
| bundle size | 4,358,960 B | 78,023,728 B (see note) |
| nested RPF9 archives | 3 | 5 |
| PSIN files | **1,012** | **2,309** |
| PSIN bytes | 3,477,872 | 75,665,664 |
| version word | 22 | absent; `+0x08` is the first block tag |
| name pool | 8-byte entries; 13,440 total / 3,223 distinct | absent |
| blocks per file | 4 | 3-49 (median 17) |
| records | 92,608 | 473,870 typed (838,284 fallback) |
| schema structures | 4 distinct | 88 distinct (6-64 per file) |
| distinct field hashes | 19 | 228 |
| max fields / structure | 10 slots | 122 |
| max structure size | 80 B | 784 B |
| distinct block tags | 4 | 72 |
| `LSNS` tables | 1 per file (1,012) | 1-3 per file (5,890) |
| `LSNS` records | 58,697 | 592,335 |

Note on the unversioned bundle: the file was being written by another process during
analysis. It grew from 77,433,181 B to 78,023,728 B and gained a fifth header.
The canonical corpus is the 78.0 MB state. `rpf9-extract` split 39 files at
stored pages; the canonical corpus reassembled them and verified
`CHKS.file_size`. Always record size and hash before re-extracting.

## 3. Byte layout

### 3.1 Chunk chain

```layout
title: PSIN chunk
size: 8 + payload
fields:
  - {at: 0x00, size: 4, type: "char[4]", name: ident, level: proven, note: "PSIN, LSCH, LENM, LSNS, LGID, LRSC, CHKS"}
  - {at: 0x04, size: 4, type: u32be, name: length, level: proven, note: "includes the 8-byte header; next chunk = offset + length"}
  - {at: 0x08, size: "length - 8", type: bytes, name: payload, level: proven}
```

All 1,012 v22 files use exactly `PSIN LSCH LENM LSNS LGID LRSC CHKS`. unversioned uses
the same four leading sections; repaired files also carry the 116-byte
`LGID`(8) + `LRSC`(88) + `CHKS`(20) trailer.

### 3.2 `PSIN` section

```layout
title: PSIN section (v22)
size: section length
fields:
  - {at: 0x00, size: 4, type: "char[4]", name: magic, value: "PSIN", level: proven}
  - {at: 0x04, size: 4, type: u32be, name: section_length, level: proven, note: "equals the offset of LSCH"}
  - {at: 0x08, size: 4, type: u32le, name: version, value: 22, level: proven, note: "22 in the versioned corpus; the unversioned corpus has no version word (first block tag instead)"}
  - {at: 0x0C, size: 4, type: u32le, name: pool_size, level: proven, note: "multiple of 8; 0 or absent in the two no-pool v22 files"}
  - {at: 0x10, size: 16, type: descriptor, name: descriptor[], level: proven, note: "repeats until the terminator; one per block"}
  - {at: "terminator", size: 16, type: "u64 0xAAAAAAAAAAAAAAAA + u64 0x7070707070707070", name: terminator, level: proven}
  - {at: "after terminator", size: "pool_size", type: "u8[pool_size]", name: pool, level: proven, note: "8-byte entries; 64-bit hashes or encoded values; function unknown"}
  - {at: "align 16", size: "rest of section", type: "block[]", name: blocks, level: proven, note: "in descriptor order, each 16-byte aligned; block_end = align16(start + size)"}
```

```layout
title: PSIN block descriptor
size: 0x10
fields:
  - {at: 0x00, size: 8, type: u64le, name: unresolved_pointer, value: 0xAAAAAAAAAAAAAAAA, level: proven, note: "placeholder for a pointer that is not serialized"}
  - {at: 0x08, size: 4, type: u32le, name: block_tag, level: proven, note: "0x85B4C631, 0x01393259, 0xDE396FE2, 0xAEB623D8 in v22"}
  - {at: 0x0C, size: 4, type: u32le, name: block_size, level: proven}
```

Invariant checked on every file:
`data_offset + Σ align16(block_size) == section_end`.

v22 block tags:

| tag | files | total bytes | stride | meaning |
|---|---:|---:|---:|---|
| `0x85B4C631` | 1,012 | 1,012,608 | 16 | property records |
| `0x01393259` | 1,012 | 326,064 | 16 | tree nodes |
| `0xDE396FE2` | 1,012 | 80,960 | 80 | attribute groups |
| `0xAEB623D8` | 855 | 95,148 | 12 | 3-D positions |

### 3.3 Record blocks

```layout
title: Property record (0x85B4C631)
size: 0x10
fields:
  - {at: 0x00, size: 4, type: u32le, name: name_hash, level: proven, note: "joaat of a lowercase identifier: item, flags, heading, position, name, id, val, type, datatype, scene, persistentcharacters"}
  - {at: 0x04, size: 4, type: u32le, name: value, level: proven, note: "usually a 32-bit hash, sometimes a small integer"}
  - {at: 0x08, size: 4, type: u32le, name: index, level: observed, note: "small per-property ordinal"}
  - {at: 0x0C, size: 1, type: u8, name: kind, level: observed, note: "1..5; corpus: 13,257 / 15,277 / 14,739 / 10 / 20,005"}
  - {at: 0x0D, size: 1, type: u8, name: flag, value: 1, level: observed}
  - {at: 0x0E, size: 2, type: u16le, name: zero, value: 0, level: observed}
```

```layout
title: Tree node (0x01393259)
size: 0x10
fields:
  - {at: 0x00, size: 4, type: u32le, name: name_hash, level: proven, note: "record 0 of every file is root (0xC090AFAD) with parent 0xFFFF"}
  - {at: 0x04, size: 2, type: u16le, name: parent, level: proven, note: "0xFFFF = none"}
  - {at: 0x06, size: 2, type: u16le, name: ordinal, level: proven}
  - {at: 0x08, size: 2, type: u16le, name: link_a, level: unknown, note: "0xFFFF = none; child or next"}
  - {at: 0x0A, size: 2, type: u16le, name: link_b, level: unknown}
  - {at: 0x0C, size: 2, type: u16le, name: link_c, level: unknown}
  - {at: 0x0E, size: 1, type: u8, name: tag, level: unknown}
  - {at: 0x0F, size: 1, type: u8, name: flag, value: 1, level: observed}
```

```layout
title: Position (0xAEB623D8)
size: 0x0C
fields:
  - {at: 0x00, size: 4, type: f32le, name: x, level: proven, note: "plausible world coordinate, e.g. -648.41"}
  - {at: 0x04, size: 4, type: f32le, name: y, level: proven, note: "e.g. 215.62"}
  - {at: 0x08, size: 4, type: f32le, name: z, level: proven, note: "e.g. 2.59"}
```

```layout
title: Attribute group (0xDE396FE2)
size: 0x50
fields:
  - {at: 0x00, size: 80, type: "5 x {u32 a, u32 b, u32 kind, u32 0}", name: groups, level: observed, note: "a == b in every record; the first group usually equals the total property count, later groups are per-kind counts"}
```

### 3.4 Schema (`LSCH`)

```layout
title: LSCH structure header
size: 0x20
fields:
  - {at: 0x00, size: 4, type: u32le, name: name_hash, level: proven}
  - {at: 0x04, size: 4, type: u32le, name: def_hash, level: unknown}
  - {at: 0x08, size: 2, type: u16le, name: flags, level: unknown}
  - {at: 0x0A, size: 2, type: u16le, name: zero, value: 0, level: observed}
  - {at: 0x0C, size: 8, type: u64le, name: unresolved_pointer, value: 0xAAAAAAAAAAAAAAAA, level: proven}
  - {at: 0x14, size: 4, type: u32le, name: size, level: proven, note: "element size; equals the sum of field sizes"}
  - {at: 0x18, size: 2, type: u16le, name: zero_18, value: 0, level: observed}
  - {at: 0x1A, size: 2, type: u16le, name: field_count, level: proven}
```

```layout
title: LSCH field
size: 0x10
fields:
  - {at: 0x00, size: 4, type: u32le, name: name_hash, level: proven, note: "name 0xE6E17F14, attributes 0x749DBB9E, x/y/z 0x9303A5E5 / 0x80950108 / 0xB6606C9E"}
  - {at: 0x04, size: 4, type: u32le, name: offset, level: proven}
  - {at: 0x08, size: 2, type: u16le, name: type, level: proven, note: "see type table"}
  - {at: 0x0A, size: 2, type: u16le, name: arg, level: unknown}
  - {at: 0x0C, size: 4, type: u32le, name: ref, level: unknown, note: "enum reference for the property struct"}
```

Recovered type codes, pinned because structure sizes sum exactly:

| code | size | interpretation | confidence |
|---|---:|---|---|
| `0x01` | 1 | bool | observed |
| `0x11` | 1 | u8 | observed |
| `0x13` | 2 | u16 | observed |
| `0x14` | 4 | f32 | observed |
| `0x15` | 4 | u32 | observed |
| `0x4A` | 4 | 32-bit hash | observed |
| `0x5C` | 16 | inline struct | observed |
| `0x60` | 1 | enum (u8) | observed |

### 3.5 `LENM`, `LGID`, `LRSC`, `CHKS`

```layout
title: LENM enum
size: 128 (truncated from 136)
fields:
  - {at: 0x00, size: 4, type: u32le, name: name_hash, value: 0x649ECF8E, level: observed}
  - {at: 0x04, size: 4, type: u32le, name: def_hash, value: 0x3EBEEADA, level: observed}
  - {at: 0x08, size: 4, type: u32le, name: value_count, value: 6, level: observed}
  - {at: 0x0C, size: 24, type: "u32le[6]", name: values, level: unknown, note: "0x665E1B60, 0x7F1EBDFC, 0xD685D68F, 0x2339EEB0, 0x3D39B587, 0xA038DF91; none resolve through gta6.db"}
  - {at: 0x24, size: 104, type: bytes, name: tail, level: unknown, note: "every file truncates the final entry by 8 bytes"}
```

`LGID` is an 8-byte empty marker. `LRSC` starts with `0DRP`, version byte `0x7A`,
and at `+0x10` a block count that matches the descriptor count in 1,010/1,012
files (the two no-pool files report 3 vs 4).

```layout
title: CHKS trailer payload
size: 0x0C
fields:
  - {at: 0x00, size: 4, type: u32be, name: file_size, level: proven, note: "matches the logical file size in 1,012/1,012"}
  - {at: 0x04, size: 4, type: u32be, name: checksum, level: unknown, note: "joaat (seed 0 / 0x3FAC7125), CRC-32, Adler-32 and rotational variants all fail"}
  - {at: 0x08, size: 4, type: "char[4]", name: tag, value: "zppp", level: observed, note: "0x7A707070"}
```

### 3.6 `LSNS` fingerprint table

Both generations use the same little-endian header.

```layout
title: LSNS header
size: 12, 20 or 28
fields:
  - {at: 0x00, size: 4, type: u32le, name: table_count, level: proven, note: "1 in every v22 file; 1..3 in unversioned (119 / 799 / 1,391 files)"}
  - {at: 0x04, size: 2, type: u16le, name: flags, value: 0x0101, level: observed}
  - {at: 0x06, size: 2, type: u16le, name: reserved, value: 0, level: observed}
  - {at: "0x08 + 8*i", size: 4, type: u32le, name: "table_size[i]", level: proven, note: "0 <= i < table_count; every size is a multiple of 16"}
  - {at: "0x0C + 8*i", size: 4, type: u32le, name: "table_id[i]", level: unknown, note: "0 <= i < table_count - 1; 0x0000011C and 0x00000207 in unversioned files"}
  - {at: "header_size", size: "sum(table_sizes)", type: "record[]", name: tables, level: proven, note: "concatenated; header_size = 8 + 4*count + 4*(count-1)"}
```

```layout
title: LSNS record
size: 0x10
fields:
  - {at: 0x00, size: 8, type: u64le, name: fingerprint_lo, level: unknown, note: "uniformly distributed, always > 2^32"}
  - {at: 0x08, size: 8, type: u64le, name: fingerprint_hi, level: unknown, note: "one-to-one with the low half at this scale; not a simple function of it"}
```

Records are unique inside a file and repeat across files exactly when a document
reuses a name. That is a per-file deduplicated set of opaque name fingerprints.
Count correlates with record hashes at r = 0.989.

No codec decodes the tables: zlib, raw deflate, gzip, bzip2, lzma/xz, LZ4 block,
zstd, Brotli and snappy all fail with strict full-consumption checks; the Oodle
framing walker accepts **0/6,902** tables. **[proven]** that `LSNS` is not a
compressed stream.

No tested 128/64-bit hash matches either half: XXH3-128/64, XXH64,
CityHash128/64, MurmurHash3-x64-128, MD5, SHA-1, SHA-256 and BLAKE2b-128 over
182,407 candidate names in UTF-8, lower-case, upper-case and UTF-16LE give zero
hits. Cross-archive overlap is zero, which is consistent with a per-archive salt.

## 4. Decoded vs open

| Item | State | Confidence | Evidence |
|---|---|---|---|
| chunk chain, lengths, order | decoded | proven | 1,012/1,012 exact; unversioned 2,309/2,309 after repair |
| PSIN header, descriptors, block layout | decoded | proven | `data_offset + Σ align16 == end` on every file |
| property record 16 B | decoded | proven | 63,288 records; names resolve |
| tree node 16 B | decoded | proven | `root` in every file, u16 links, 0xFFFF sentinels |
| position block | decoded | proven | round-trips as world coordinates |
| attribute group | partially decoded | observed | 5 count groups; exact meaning unconfirmed |
| schema type codes | decoded | observed | sizes sum exactly |
| `0x100` variant slots | located | unknown | layout known, meaning unknown |
| `LENM` semantics | located | unknown | six values unresolved |
| `LSNS` framing | decoded | proven | 100 % 16-byte lengths, header sums exact |
| `LSNS` fingerprint function | **unknown** | unknown | no codec, no hash family, zero cross-archive overlap |
| PSIN bytecode / VM | **not present** | proven-negative | no opcode alphabet, code page, native table or entry point |

**Smallest decisive next experiment.** For `LSNS`, build matched document pairs
from `story000-script-repaired`: same schema family, same section ordinal, one
changed typed value and otherwise identical values. Compare the set difference
against size-matched random pairs and hold out a separate schema family. A
one-field change that produces a stable, selective fingerprint delta would
identify what the 128-bit record hashes, even without the function.

## 6. Open questions

:::open[What is the `LSNS` 128-bit fingerprint?]
Framing is proven; the function is not any standard 64/128-bit hash over 182,407
candidate names, and no codec decodes the tables. Needed: the EXE's
implementation, one known `(record, plaintext)` pair, or the per-archive key.
:::

:::open[What do the `LSNS` table IDs `0x11C` and `0x207` mean?]
They are constant while table sizes vary independently, so they are not sizes.
They may be type or seed markers. The EXE's writer or reader would settle it.
:::

:::open[What is the `CHKS` checksum?]
It is not joaat (seed 0 or `0x3FAC7125`), CRC-32, Adler-32, or a rotational
variant over the whole file, header-excluded, or checksum-zeroed. The EXE's
implementation is the direct route.
:::

:::open[Does any container in this package carry script bytecode?]
No `.ysc` / `.sco` / `script_program` / `bytecode` structure was found in
`script.rpf`, `story000_script.rpf`, the sampled `data.rpf` / `packs.rpf` /
minigame bundles, or the first 512 MiB of the 20 GB `story000.rpf`. A full-file
motif scan over 20 GB found 4 `.ysc`, 6 `PSVM`, 5 `SCRS` and 4 `PSIN` - the
random-collision floor, with no headers. If script logic ships here, it is inside
compressed RSC8 bodies and has not been identified.
:::

# TTPF / `RDS5` terrain and UI tables

The loose virtual-texture database under `data/ttdb`: a plaintext `RDS5` header
and 8-byte index, an undecoded `ETPF` lookup block, and payload pages that are
either exact zlib streams or BCPack-class opaque blocks.

## What it is for

`.ttpf` files are not archives and not heightfields. They are **virtual-texture
page stores** used by the terrain, map, interior, ped, prop, weapon, lighting,
UI and vehicle systems. The `RDS5` index gives each record a stored byte offset,
a tag and a logical address in an expanded shard; the payload is a bare texel
array (RGBA8, BC1, BC3, rarely f16) with no embedded header. Type and geometry
therefore come from the index/`ETPF` side, not from the page.

The format matters because it is the one large world asset family with a
**plaintext index**. Unlike RPF9, names and logical sizes are not encrypted.
That makes it the project’s cleanest large-scale texture pipeline: 1,014,453
indexed pages were classified, 908,953 inflate exactly, and 24 material pages
were joined to a drawable and replayed on a GPU.

The two codecs split cleanly:

* **zlib pages** (`tag & 0x04 == 0`) decode exactly: 908,953 pages, 123.8 GiB
  decoded, 89.6 % of the corpus.
* **BCPack-class pages** (`tag & 0x04 != 0`) are identified and **blocked**:
  105,500 pages, 15.2 GiB decoded, 10.4 %. The bitstream is NDA-only and no
  decoder is shipped.

On-disk magic is `RDS5` (`52 44 53 35`); the project calls the family “TTPF”
from the `.ttpf` extension. Both names refer to the same container.

## Byte layout

All values little-endian. “Page” means a 0x100-byte-aligned file offset.
“Logical” means the expanded-shard address.

```layout
title: RDS5 / TTPF container
size: variable
fields:
  - {at: 0x00, size: 4, type: "char[4]", name: magic, value: "RDS5", level: proven}
  - {at: 0x04, size: 4, type: u32le, name: entry_count, level: proven, note: "3 .. 48,852 observed"}
  - {at: 0x08, size: 4, type: u32le, name: field_a, level: proven, note: "low 32 bits of the exclusive logical end offset; multiple of 0x1000"}
  - {at: 0x0C, size: 4, type: u32le, name: field_b, level: observed, note: "0x16000000 or 0x16000001; low bit clusters with multi-shard sets; exact meaning inferred"}
  - {at: 0x10, size: "8 * entry_count", type: "entry[]", name: index, level: proven, note: "one u32 key + one u32 val per entry"}
  - {at: "align_0x100(index_end)", size: 16, type: "ETPF header", name: etpf, level: proven, note: "ETPF, 0x27A, u32 count, u32 body_bytes"}
  - {at: "etpf + 0x10", size: "body_bytes", type: "u8[]", name: etpf_body, level: unknown, note: "bit-packed; not decoded; preserved verbatim"}
  - {at: "etpf_end", size: 32, type: "u8[32]", name: post_etpf_value, level: unknown, note: "provable in platform.ttpf as exactly 32 random bytes at 0x120..0x140; a keyed digest/salt or pointer is hypothesised"}
  - {at: "post_etpf_value + 32", size: "to next 0x100", type: "u8[]", name: unindexed_region, level: unknown, note: "high entropy; 0 B .. 577 KB; no index entry covers it"}
  - {at: "align_0x100", size: "variable", type: "payload pages", name: payloads, level: proven, note: "records start at (key & 0xFFFFFF) << 8, 256-byte aligned, back to back"}
```

### Index entry

```layout
title: RDS5 index entry
size: 8
fields:
  - {at: 0x00, size: 4, type: u32le, name: key, level: proven, note: "tag<<24 | (stored_offset>>8)"}
  - {at: 0x04, size: 4, type: u32le, name: val, level: proven, note: "(hi<<16)|lo; low 16 = page in bank, bits 16..19 = bank, bits 20..31 = trailing zero padding"}
```

Decoding:

```text
page           = (key & 0x00FFFFFF) << 8        # stored byte offset, 0x100-aligned
tag            = key >> 24                     # 8-bit record tag
subpage        = tag >> 6                      # 4 KiB subpage inside a 16 KiB page
codec hint     = zlib if (tag & 0x04) == 0 else BCPack-class
stored_source  = page(i+1) - page(i) - (val >> 20)
```

The `val >> 20` correction is important: bits 20-31 are the record’s trailing
zero count, not an address. `page span - padding` is the exact stored source
length, checked against the RFC 1950 end-of-stream boundary on 541 sampled zlib
pages. Two streams genuinely end in a `0x00` byte, so a `rstrip(b"\0")` length
is too short; use the index value.

### Logical address and decoded size

The second address space describes the expanded shard:

```text
logical_offset = ((val_hi & 0xf) << 30) | (val_lo << 14) | ((tag >> 6) << 12)
decoded_size   = logical_offset(next) - logical_offset(current)
```

The low 4 bits of `val_hi` select the 1 GiB bank; `val_lo` selects the 16 KiB
page in that bank; the top two tag bits select the 4 KiB subpage. The final
entry matches physical EOF, and its logical end matches the header’s `+0x08`
word modulo 2³². All 8,919 sampled zlib streams matched their predicted size,
including streams at bank boundaries. A range read across 4 GiB in
`ttdb_maps_0_7.ttpf` reproduced 114,688 bytes from two independently inflated
source pages.

### `ETPF` and the texture lookup

`ETPF` is the last unknown in the container. Its header is constant-tagged and
its body is a bitstream, not a fixed-stride table:

| File | ETPF `count` | `body_bytes` | bits/entry |
|---|---:|---:|---:|
| `platform` | 1 | 16 | 128.0 |
| `graphics` | 912 | 17,040 | 149.5 |
| `terrain_0_7` | 8,946 | 191,008 | 170.8 |
| `maps_3_7` | 17,678 | 540,944 | 244.8 |
| `ui` | 10,013 | 319,776 | 255.5 |

The body is dominated by `00 01 03 07 0F 1F 3F 7F` and `C0 E0 F0 F8`-type
bytes (entropy 3.8) and contains repeated 16-byte motifs such as
`1F C0 07 10 E0 00 20 01 | 0C 00 00 00 00 00 00 00`. It is not zlib, raw
deflate, gzip or LZ4, and contains no ASCII after bit rotations. `bits/entry`
is not constant, which rules out a fixed-stride table.

After the `ETPF` header there are `count` 16-byte descriptors, followed by
`count` 8-byte key pairs sorted by their second word. Matching ordinal selects
the descriptor. Its third word stores the first logical page in the low 21 bits,
in 4 KiB units; the next descriptor’s first page (or the terminal index entry)
ends the range. All **357,115** descriptor starts across 57 shards match an
exact index boundary, with strictly increasing starts in each shard.

## What the dump contains

Two extraction snapshots exist and should not be mixed:

* The completed terrain scan: **57 shards**, **1,026,833 data entries**, plus
  108,605 alternate-tag entries with 16.80 GB of declared output.
* The texture-codec census: **46 `.ttpf` files** present in the later copy
  (56.5 GiB at the end, versus 42 files / 25.6 GiB at the start of the earlier
  work), **1,014,453 indexed pages** classified across those 46
  header-bearing shards.

The 46-file census is the current codec authority; the 57-shard figures are the
current logical-address/lookup authority. The difference is package extraction
progress, not a format change.

Codec split over the 46 header-bearing shards:

| Codec | Pages | Share | Decoded bytes | Stored span | Span ratio |
|---|---:|---:|---:|---:|---:|
| zlib (`tag & 0x04 == 0`) | 908,953 | 89.6 % | 132,949,319,680 (123.8 GiB) | 48,900,116,480 | 0.368 |
| BCPack-class (`tag & 0x04 != 0`) | 105,500 | 10.4 % | 16,272,408,576 (15.2 GiB) | 12,079,605,760 | 0.7425 |

Per tag flag:

| Codec | Tag flags | Pages | Decoded | Span ratio |
|---|---|---:|---:|---:|
| BCPack | `0x04` | 100,020 | 14.91 GB | 0.729 |
| BCPack | `0x0c` | 35 | 10.6 MB | 0.737 |
| BCPack | `0x14` | 325 | 77.7 MB | 0.812 |
| BCPack | `0x1c` | 5,120 | 1.27 GB | 0.900 |
| zlib | `0x00` | 908,608 | 132.86 GB | 0.368 |
| zlib | `0x10` | 77 | 1.6 MB | 0.955 |
| zlib | `0x18` | 268 | 82.9 MB | 0.859 |

Representative shards:

| File | MiB | Entries | zlib % | Opaque % | `field_a` | `field_b` |
|---|---:|---:|---:|---:|---|---|
| `graphics` | 5.9 | 1,550 | 70.4 | 28.8 | `0x077DB000` | `0x16000000` |
| `maps_3_7` | 1,698.4 | 48,852 | 87.1 | 12.9 | `0x1E919000` | `0x16000001` |
| `terrain_0_7` | 2,646.5 | 24,376 | 65.1 | 34.8 | `0x0A595000` | `0x16000001` |
| `interiors_2_3` | 818.3 | 19,073 | 87.3 | 12.6 | `0xA8820000` | `0x16000000` |
| `peds_3_3` | 912.9 | 22,179 | 89.6 | 10.3 | `0x84A3B000` | `0x16000000` |
| `ui` | 800.0 | 11,912 | 57.0 | 43.0 | `0x52E74000` | `0x16000000` |
| `weapons` | 1,323.2 | 8,497 | 99.9 | 0.1 | `0xA1FC3000` | `0x16000000` |
| `platform` | 0.2 | 3 | 98.2 | 0.0 | `0x00081000` | `0x16000000` |

`graphics.ttpf` is **truncated** in this copy: its index addresses a 34.4 MiB
space (`last page 0x020D1500`) but the file is 6,238,671 B; only 391 of 1,550
records are present and the last zlib stream ends mid-stream. That is an
interrupted extraction, not a format variant. Zero-filled holes are also common
(12-37 % all-zero pages depending on shard), so content extraction is complete
only after the copy settles.

### Payload formats

| Kind | Where | Evidence |
|---|---|---|
| raw RGBA8 | `graphics`, some `ui` | 4-byte pixels, alpha ≈ `0xEF`; renders as photo/terrain fragments |
| BC1 / DXT1 | `terrain_*`, `maps_*` | 98-100 % of 8-byte blocks have `c0 > c1` |
| BC3 / DXT5 | some terrain pages | 16-byte blocks, small alpha-endpoint set |
| f16 grid | rare `maps_*` page | 128×128 half-floats, 0…0.96; a ramp, not a heightfield |
| BCPack-class | alternate tag families | high entropy; identified, no decoder |

No decompressed payload contains an embedded `DDS `, `RSC8`, `RSC7`, `GFX*`,
`RBF0`, `PSIN`, `ADAT`, `RDS5` or `ETPF` header: 321 sampled zlib payloads gave
zero hits. The pages are bare texel arrays; all type/geometry metadata is on the
index/`ETPF` side or above.

Payloads ≥ 512 px decode with horizontal streaking. Splitting a 512² payload
into four 256² tiles did not remove it, so the cause is content or a console
swizzle, not a simple tile order. 256² pages decode cleanly. Treat larger pages
as “decode but verify” until the swizzle is resolved.

### Family schemas

The container is parsed, but the per-family record schema is not. What is
documented is the payload format and the shard-level statistics; what is not is
what each family’s records mean.

| Family group | Pages / entries known | Schema state |
|---|---|---|
| `terrain_*`, `terrain_image_based_*` | 24k-25k entries per 2.5 GiB shard; BC1/BC3 pages | **undocumented**; no world cell/UV mapping |
| `maps_*` | 47k-49k entries per 1.6 GiB shard; BC1, rare f16 | **undocumented**; no map-cell mapping |
| `interiors_*` | 19k entries in `interiors_2_3` | **undocumented** |
| `peds_*`, `props_*`, `vehicles_*` | 16k-34k entries; texture pages | **undocumented** |
| `graphics`, `ui` | 1.5k / 11.9k entries; RGBA8 tiles | **undocumented**; UI layout not joined |
| `lighting`, `weapons`, `octa_imposters`, `platform` | 3k-8.7k entries | **undocumented** |
| Material lookup | 24 pages in `n01_w09_010_lod` | **decoded to page ranges**; 9 zlib, 15 blocked |

There is no name table and no plaintext string in the corpus. “Which texture is
this?” is answered only by joining a material’s two stored words at `+0x08` /
`+0x0c` to the index, as the material resolver does. World coordinates and
asset-key links are not in the plaintext `.ttpf`.

## Decoded vs open

| Layer | State | Evidence / smallest decisive next experiment |
|---|---|---|
| `RDS5` header and index | proven | 57 shards / 1,026,833 entries; exact `0x100` alignment |
| Stored offset (`key`) | proven | every zlib stream starts at `page`; `max(page)<<8 == EOF` on complete shards |
| Logical address (`val`) | proven | 8,919/8,919 sampled zlib sizes; 4 GiB range read |
| Trailing-padding field | proven | 541/541 sampled zlib pages and 535/535 alternate pages |
| `ETPF` descriptor lookup | proven | 357,115 descriptor starts across 57 shards; all exact index boundaries |
| zlib pages | proven | 9/9 material pages; 908,953 classified; every sampled stream inflates exactly |
| BCPack identification | observed (strong) | 105,500/105,500 have the fixed prefix bit; 0 Oodle framings; exact BCn sizes |
| BCPack decode | **blocked** | Licensed GDK XBTC/MDU only; `bcpack.decode()` always refuses |
| BC1 vs BC4 for the 15 material pages | **open** | Both are 8 B/block; decode record 24244 (6,783 source bytes, 8,192-byte destination) with a synthetic BC1 and BC4 control before trusting either |
| `ETPF` body | **open** | Locate bit-width distribution; test canonical Huffman/ANS over the observed motifs; cross-check `val_hi`/`val_lo`. `platform` (16 bytes) is the cheapest case |
| 32-byte post-`ETPF` value | **open** | Compare two files whose payloads differ: digest vs salt vs pointer. `platform` isolates the 32 bytes |
| Unindexed high-entropy region | **open** | Test whether it is a keyed name/size table; compare shards with identical index geometry |
| Family schemas / world mapping | **open** | A higher-level world-cell/asset join; `levels.rpf` TOC is encrypted, so the `ETPF`/unindexed side is the remaining plaintext candidate |
| Heightfield extraction | **negative** | One 128×128 f16 ramp exists, not a heightfield; `terrain_*` is texture pages. No further heightfield search is warranted |
| ≥512 px swizzle | **open** | Test Xbox 4 KiB block swizzles on a known 512²/1024² page and score on content, not only neighbour delta |

## BCPack: identified, not decoded

The opaque family is **Microsoft BCPack**, the BCn storage-compression stream of
the Xbox DirectStorage memory-decompression unit, in an 8-byte-block mode (BC1
or BC4). The evidence is positive but indirect:

* bit `0x10` is set in bytes 0-7 of **105,500 / 105,500** alternate pages, an
  8-bit-wide invariant (random collision probability ≈ 2⁻⁸);
* byte 1 is `0xDE` in 90 % of a 2,530-page sample, and the body is flat at
  **7.99 bit/byte** from ~0x20, byte-aligned and zero-padded;
* no length or geometry field exists in the prefix: an exhaustive search over
  2,032 pages, bit offsets 0-0x180, widths 1-24, both bit orders, against
  decoded size, block count and encoded length found zero fields matching ≥90 %;
* the stream is not zlib/gzip/deflate, LZ4, Brotli, LZMA, bzip2, zstd or snappy
  at offsets 0-0x40 (400 pages), and it is **not Oodle**: Oodle’s public framing
  requires `byte0 & 0x0F == 0x0C` and `byte0 >> 4 & 3 == 0`, satisfied by
  **0 / 105,500** pages;
* declared decoded sizes are exact BCn page sizes; tag bit `0x08` marks a
  16-byte-block format in 96.4 % of cases (4,969 / 5,155), the per-page
  equivalent of BCPack’s `BC1` vs `BC2/3/5/6H/7` mode;
* 66 groups of alternate payloads are byte-identical across shards; 12 were
  verified to the last non-zero byte, so the stream is deterministic and
  content-addressed.

The bitstream is specified only in the NDA XBTC documentation. There is no
public rANS table, lane count, endpoint/index split or header. `ttpftool.bcpack`
therefore exposes `identify()` and a `decode()` that always raises
`CodecUnavailable`; it never returns an approximation. The legal route is a
licensed Xbox GDK (XBTC, PC side) or the console MDU.

**Do not call BCPack “Oodle.”** The earlier terrain report listed Oodle as one
of two viable explanations for the opaque codec. The later codec report tested
Oodle’s own framing and rejected it on every alternate page. Oodle remains a
reasonable prior for *other* opaque streams (for example LSNS), but not for
these pages.


## Open questions

:::open[What does the ETPF body encode?]
It is a bit-packed stream with 149.5-255.5 bits/entry depending on the file, no
fixed stride and no ASCII. Test a canonical Huffman/ANS over the observed
16-byte motifs and cross-check the decoded fields against `val_hi`/`val_lo`.
Start with `platform` (16 bytes), then `graphics` (17,040 bytes).
:::

:::open[Are the 15 blocked material pages BC1 or BC4?]
Both are 8 bytes per 4×4 block and both are legal BCPack modes, so size alone
cannot choose. Record 24244 is the smallest case: 6,783 source bytes, 8,192-byte
destination, 128×128. Build synthetic BC1 and BC4 fixtures at that size and
validate the harness before any real page.
:::

:::open[What is the 32-byte value after ETPF?]
In `platform.ttpf` the unindexed region is exactly 32 random bytes at
`0x120..0x140`, then zeros. It is not SHA-256/BLAKE2s/SHA3-256 of the obvious
regions. Compare two files whose payloads differ and test digest, salt and
pointer readings.
:::

:::open[How are the per-family records meant to be consumed?]
The index and `ETPF` give page geometry, but not what a terrain, map, interior,
ped or UI record represents. A higher-level material/world join is needed; the
plaintext `.ttpf` has no names and no world coordinates. The smallest start is
a family whose records are already joined to a known material, such as
`n01_w09_010_lod`.
:::

:::open[What causes the ≥512 px streaking?]
The pages decode to plausible colours but streak horizontally; splitting into
256² tiles did not fix it. Test Xbox 4 KiB block swizzles on one known 512²
page and require a clean image, not merely a lower neighbour-difference score.
:::

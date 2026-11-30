# RSC8 textures

Purpose: GTA VI texture dictionaries and texture records - dimensions, mip
count, `sga` format, tile mode - plus the TTDB page stream that stores the texel
data and the BCPack-class pages that remain blocked.

Status: **live**. BC1/2/3/4/5, RGBA8/BGRA8 and the small uncompressed formats
decode. Tile mode 5 and BCPack are open. The RSC8 envelope itself is documented
in [`rsc8.md`](03-resources.md); this page covers the texture payload.

## 1. What it is for

A `.#tx` / texture dictionary is an RSC8 resource with a system stream (header,
name hashes, record array) and a graphics stream (texel pages). The engine
resolves a texture by name hash, reads its record for width/height/depth/format/
mips, and binds the graphics pages as an SRV. On Xbox the pages may be stored
with zlib or with BCPack (the DirectStorage memory-decompression path) before
the GPU swizzle. Decoding a page therefore means: pick the path from the page
tag, inflate or BCPack-decode, then de-tile.

## 2. Corpus

### 2.1 Texture records

| census | records | scope |
|---|---:|---|
| sample dictionaries | 22 | 3 sample dictionaries |
| archive slice, committed export | 95 | 7 dictionaries, first 64 MiB of `textures.rpf` |
| wider enumeration | 274 | 12 dictionaries, same 64 MiB window |
| format census | 316 | 60 archive entries, first 128 MiB |
| tile-mode census | 117 | 22 sample + 95 archive records; **all tile mode 5** |

Format census over 316 records: BC7_UNORM 99, BC3_UNORM 59, BC1_UNORM 39,
BC7_UNORM_SRGB 33, R8G8B8A8_UNORM_SRGB 22, BC1_UNORM_SRGB 18, BC5_UNORM 10,
BC4_UNORM 8, B8G8R8A8_UNORM 5, R8_UNORM 4, BC6H_UF16 4, A8_UNORM 3,
BC3_UNORM_SRGB 2, R8G8B8A8_UNORM 2, R16_FLOAT 2, R16G16B16A16_FLOAT 2,
R8G8_UNORM 1, BC2_UNORM 1, R32_FLOAT 1, R16_UNORM 1. **[observed]**

Validation: a BC3 DDS decodes **byte-identically** to Pillow's independent DDS
reader (0 differing bytes of 1,048,576 for `directionalgunshot`); all exported
DDS open in Pillow, including DX10 BC7. **[proven]**

### 2.2 TTDB pages

All 46 `.ttpf` shards present in this copy carry an `RDS5` header.
**1,014,453 indexed pages** were classified:

| codec | pages | share | decoded bytes | stored span | ratio |
|---|---:|---:|---:|---:|---:|
| zlib (`tag & 0x04 == 0`) | 908,953 | 89.6 % | 132,949,319,680 (123.8 GiB) | 48,900,116,480 | 0.368 |
| BCPack-class (`tag & 0x04 != 0`) | **105,500** | **10.4 %** | 16,272,408,576 (15.2 GiB) | 12,079,605,760 | 0.743 |

Format split by declared decoded size:

| format | BCPack pages | zlib pages |
|---|---:|---:|
| BC1 (8 B / 4×4) | 84,647 | 420,908 |
| 1 B/texel (BC2/3/5/6H/7) | 5,202 | 264,698 |
| 2 B/texel | 21 | 36,870 |
| RGBA8 (4 B/texel) | 6 | 32,010 |
| RGBA16F | 0 | 1,579 |
| other-0.750 (12 B / 4×4, unresolved) | 15,154 | 116,100 |
| other (odd chains, cubes/arrays) | 470 | 36,788 |

Material baseline: **24 pages, 9 zlib exact, 15 blocked, 0 mismatches** across
five shards. The 15 blocked pages are the smallest honest test set, not the
corpus result. **[proven]**

## 3. Byte layout

All integers little-endian.

### 3.1 Texture dictionary header

```layout
title: RSC8 texture dictionary header
size: 0x40 before the first texture record
fields:
  - {at: 0x00, size: 8, type: u64le, name: zero, value: 0, level: observed}
  - {at: 0x08, size: 8, type: u64le, name: name_dictionary_ptr, level: proven, note: "0x50000000-based system pointer"}
  - {at: 0x10, size: 8, type: u64le, name: zero_10, value: 0, level: observed}
  - {at: 0x18, size: 4, type: u32le, name: zero_18, value: 0, level: observed}
  - {at: 0x1C, size: 4, type: u32le, name: one_1c, value: 1, level: observed}
  - {at: 0x20, size: 8, type: u64le, name: name_hash_array, level: proven, note: "sorted name-hash array"}
  - {at: 0x28, size: 2, type: u16le, name: hash_count, level: proven}
  - {at: 0x2A, size: 2, type: u16le, name: hash_capacity, level: observed}
  - {at: 0x2C, size: 4, type: u32le, name: pad_2c, level: unknown, note: "alignment; value not interpreted"}
  - {at: 0x30, size: 8, type: u64le, name: texture_ptr_array, level: proven}
  - {at: 0x38, size: 2, type: u16le, name: texture_count, level: proven}
  - {at: 0x3A, size: 2, type: u16le, name: texture_capacity, level: observed}
  - {at: 0x3C, size: 4, type: u32le, name: pad_3c, level: unknown}
```

The graphics part starts at the first stream size for archive entries
(`system_size`); for a loose body the split is inferred from record extents and
page spacing. The header is **proven** on 3 sample and 7+ archive dictionaries.

### 3.2 Texture record

```layout
title: GTA VI texture record
size: 0x70
fields:
  - {at: 0x00, size: 8, type: u64le, name: zero, value: 0, level: observed}
  - {at: 0x08, size: 4, type: u32le, name: allocation_blocks, level: proven, note: "graphics bytes / block size"}
  - {at: 0x0C, size: 2, type: u16le, name: block_size, level: proven, note: "bytes per pixel or per 4×4 block"}
  - {at: 0x0E, size: 2, type: u16le, name: constant_8, value: 8, level: observed, note: "8 in every sample"}
  - {at: 0x10, size: 4, type: u32le, name: flags, level: unknown, note: "0x980 or 0x1380 in samples"}
  - {at: 0x14, size: 4, type: u32le, name: zero_14, value: 0, level: observed}
  - {at: 0x18, size: 8, type: u64le, name: graphics_ptr, level: proven, note: "0x60000000 + graphics-part offset"}
  - {at: 0x20, size: 8, type: u64le, name: zero_20, value: 0, level: observed}
  - {at: 0x28, size: 8, type: u64le, name: srv_ptr, level: observed, note: "SRV/aux block"}
  - {at: 0x30, size: 8, type: u64le, name: name_ptr, level: proven, note: "string_r: 8-byte header + ASCII name"}
  - {at: 0x38, size: 2, type: u16le, name: width, level: proven, note: "GTA VI position; GTA V Enhanced uses +0x18"}
  - {at: 0x3A, size: 2, type: u16le, name: height, level: proven}
  - {at: 0x3C, size: 2, type: u16le, name: depth, level: proven, note: "1 in 2-D samples, 5 in the ffx array samples"}
  - {at: 0x3E, size: 1, type: u8, name: dimension, level: observed, note: "1 = 2-D"}
  - {at: 0x3F, size: 1, type: u8, name: format, level: proven, note: "rage::sga::BufferFormat, not DXGI; see §3.3"}
  - {at: 0x40, size: 1, type: u8, name: tile_mode, level: unknown, note: "5 in every observed record (22/22 sample, 95/95 archive); meaning unresolved"}
  - {at: 0x41, size: 1, type: u8, name: anti_alias, value: 0, level: observed}
  - {at: 0x42, size: 1, type: u8, name: mip_count, level: proven, note: "confirmed by allocation gaps: clouds_high 12, non_break_glass_decals 11"}
  - {at: 0x43, size: 1, type: u8, name: zero_43, value: 0, level: observed}
  - {at: 0x44, size: 4, type: u32le, name: usage, level: unknown}
  - {at: 0x48, size: 8, type: u64le, name: srv_data, level: unknown, note: "start of the SRV block; fields not mapped"}
  - {at: 0x50, size: 32, type: bytes, name: srv_tail, level: unknown, note: "rest of the 0x70-byte record"}
```

Three independent mip-count checks: `clouds_high` 2048×2048 BC1, gap `0x2AB000`
= 2,797,568 B vs a 12-mip BC1 chain 2,796,288 B; `non_break_glass_decals`
1024×1024 BC3, gap `0x156000` = 1,400,832 B vs an 11-mip BC3 chain 1,398,128 B;
`ffx_cornergrad_*` 256×256 BC3, depth 5, mip 1, allocation `0x50000` = 5 ×
65,536 B exactly.

### 3.3 Format byte (`rage::sga::BufferFormat`)

| code | format | decoder |
|---|---|---|
| `0x1C` / `0x1D` | R8G8B8A8 UNORM / sRGB | pure Python |
| `0x57` / `0x5B` | B8G8R8A8 UNORM / sRGB | pure Python |
| `0x47` / `0x48` | BC1 UNORM / sRGB | pure Python |
| `0x4A` / `0x4B` | BC2 UNORM / sRGB | pure Python |
| `0x4D` / `0x4E` | BC3 UNORM / sRGB | pure Python |
| `0x50` / `0x51` | BC4 UNORM / SNORM | pure Python |
| `0x53` / `0x54` | BC5 UNORM / SNORM | pure Python |
| `0x5F` / `0x60` | BC6H UF16 / SF16 | `texture2ddecoder` |
| `0x62` / `0x63` | BC7 UNORM / sRGB | `texture2ddecoder` |
| `0x3D`, `0x41`, `0x38`, `0x31`, `0x36`, `0x22`, `0x55`, `0x56`, `0x73` | R8, A8, R16, R8G8, R16F, R16G16F, B5G6R5, B5G5R5A1, B4G4R4A4 | pure Python |
| `0x02` / `0x06` | R32G32B32A32F / R32G32B32F | pure Python |

Block-compressed sizes use whole 4×4 blocks:
`ceil(w/4) * ceil(h/4) * block_size`.

### 3.4 TTDB page container

`.ttpf` is `RDS5`, 0x100-byte aligned. It is not the RSC8 record; it is the page
store the record's `graphics_ptr` resolves into.

```layout
title: RDS5 header
size: 0x10
fields:
  - {at: 0x00, size: 4, type: "char[4]", name: magic, value: "RDS5", level: proven}
  - {at: 0x04, size: 4, type: u32le, name: entry_count, level: proven, note: "3 .. 48,852 in the corpus"}
  - {at: 0x08, size: 4, type: u32le, name: logical_end_low, level: observed, note: "low 32 bits of the exclusive logical end offset"}
  - {at: 0x0C, size: 4, type: u32le, name: version_flag, level: unknown, note: "0x16000000 or 0x16000001"}
```

```layout
title: RDS5 page entry
size: 0x08
fields:
  - {at: 0x00, size: "24 bits", type: u32le.bitfield, name: page_index, level: proven, note: "byte offset = (key & 0xFFFFFF) << 8; record spans page(i) .. page(i+1)"}
  - {at: "bits 24..31", size: 1, type: u8, name: tag, level: proven, note: "bit 2 (0x04) selects the codec path: 0 = zlib, 1 = BCPack-class; bits 6-7 = 4 KiB subpage"}
```

```layout
title: RDS5 value word
size: 0x04
fields:
  - {at: "bits 0..15", size: 2, type: u16le.bitfield, name: logical_low, level: proven}
  - {at: "bits 16..19", size: "4 bits", type: bitfield, name: logical_mid, level: proven}
  - {at: "bits 20..31", size: "12 bits", type: bitfield, name: padding_bytes, level: proven, note: "trailing zero padding; exact source length = page span - (val >> 20)"}
```

Logical address:

```
logical(i)    = ((val >> 16 & 0xF) << 30) | ((val & 0xFFFF) << 14) | ((tag >> 6) << 12)
decoded_size  = logical(i+1) - logical(i)
```

`val >> 20` as trailing padding was verified against the RFC 1950 end-of-stream
boundary on **541/541** sampled zlib pages and is entirely zero on **535/535**
sampled BCPack pages. It is the record's `padding_bytes` field.

The `ETPF` header follows the index at the next 0x100 boundary: `"ETPF"`,
version `0x27A`, `u32 count`, `u32 body_bytes`, then a bit-packed body that is
preserved but not decoded.

### 3.5 BCPack-class page

```layout
title: BCPack-class page prefix and body
size: 0x20 prefix + entropy body
fields:
  - {at: 0x00, size: 1, type: u8, name: prefix_00, level: unknown, note: "0x30-0x3D in 83.5 % of records; bit 0x10 set in 105,500/105,500 pages' first eight bytes"}
  - {at: 0x01, size: 1, type: u8, name: prefix_01, level: unknown, note: "0xDE in 97.6 % of terrain records, 0 % of weapons; content-conditional, not a magic"}
  - {at: 0x02, size: 6, type: "u8[6]", name: prefix_02, level: unknown, note: "bytes 2..7; bit 0x10 is set in bytes 0..7 on every recorded page"}
  - {at: 0x08, size: 1, type: u8, name: prefix_08, level: unknown, note: "byte after the invariant run; not measured separately"}
  - {at: 0x09, size: 1, type: u8, name: prefix_09, level: unknown, note: "< 0x10 in ~97 % of records"}
  - {at: 0x0A, size: 0x16, type: bytes, name: prefix_tail, level: unknown, note: "bias falls to 0.040 by byte 32"}
  - {at: 0x20, size: "rest", type: bytes, name: body, level: unknown, note: "7.99 bit/byte, byte-aligned, zero-padded, no internal chunk headers; rANS stream with no public spec"}
```

No geometry or length field exists in the prefix: an exhaustive search over 2,032
pages, bit offsets 0..0x180, widths 1..24, both bit orders, against decoded size,
block count, encoded length ±24/32/40/48 and their logs found **zero** fields
matching ≥ 90 %. That is expected for a hardware codec: DirectStorage supplies
the destination size and `BcpackMode` out of band.

## 4. Decoded vs open

| Item | State | Confidence | Evidence |
|---|---|---|---|
| dictionary header | decoded | proven | 3 sample + 7+ archive dictionaries |
| texture record fields | decoded | proven | dimensions/mips match allocation gaps |
| BC1/2/3/4/5 decode | decoded | proven | pure Python; BC3 DDS vs Pillow byte-identical |
| BC6H / BC7 decode | decoded | observed | via `texture2ddecoder` |
| RGBA8 / BGRA8 / R8 / A8 / R16 / R16F / R8G8 | decoded | proven | exported and opened |
| tile mode 5 | **blocked** | unknown | every record; large textures band in linear order |
| TTDB page split (zlib vs BCPack) | decoded | proven | 1,014,453 pages |
| zlib pages | decoded | proven | exact inflate on 9/9 material + 541 sampled |
| BCPack pages | **identified, not decoded** | unknown | 105,500 pages; no public specification ([texture-codec.md](04-textures.md)) |
| BC1 vs BC4 for 8-byte-block pages | **open** | unknown | both are 8 B per 4×4 block |
| `other-0.750` 12-B class | located | unknown | 131,254 pages across both codecs |

**Smallest decisive next experiment.** Record 24244 in `terrain_0_7` is the
smallest good BCPack case: **6,783 source bytes** (`span 6,912 − padding 129`),
8,192-byte destination, 128×128, zlib off, swizzle off. Run a licensed BCPack
decode with `BCPACK_MODE_BC1` first and `BC4` as the mandatory control. Validate
the harness on asymmetric synthetic BC1 and BC4 fixtures before trusting a real
page. For tile mode 5, the cheapest read-only probe is to compare the same
texture across two shards that store it byte-identically: if the stored order is
identical but the visual banding differs by page offset, the issue is de-tiling,
not the codec.

## 6. Open questions

:::open[What is tile mode 5?]
Every parsed record stores tile mode 5 at `+0x40`. GTA V Enhanced uses 255/8/13
in the same byte. Large textures show horizontal banding with seams at 512-pixel
boundaries; no tested block permutation (4×4 to 256×256, row/column/Morton) fixes
it. Needed: the `rage::sga::TileMode` table for this build, or a runtime capture.
:::

:::open[Are the 8-byte-block BCPack pages BC1 or BC4?]
Both are 8 bytes per 4×4 block and both are `DSTORAGE_BCPACK_MODE` values, so the
declared size cannot choose. Local descriptor metadata prefers BC1 67:20. A BC4
stream decoded with a BC1 parser produces a correctly sized, plausible buffer, so
a length-only check is not evidence. The ETPF descriptor's DXGI field (`d1`
bits 3-10, see [texture-codec.md](04-textures.md)) should decide
it per texture.
:::

:::open[What is the `other-0.750` class?]
12 bytes per 4×4 block appears in 131,254 pages across both codecs. It is not
used by the 15 blocked material pages and is not explained by the current
16-byte-block tag bit. A format-byte correlation would be the first probe.
:::

:::open[Is the BCPack identification certain?]
The stream carries no vendor tag. Identification rests on three facts: it is a
BCn-only entropy stream, the platform documents exactly one codec for that role
(BCPack), and Oodle is rejected by its own framing byte (0/105,500). A licensed
GDK decode settles it in one request.
:::

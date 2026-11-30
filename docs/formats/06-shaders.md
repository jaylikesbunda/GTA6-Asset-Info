# Shader archive, XDAT/NOBC containers, PSV0/FSSM

The GTA VI shader store: 26,503 named DXBC wrappers whose LLVM bitcode slot was
replaced by `XDAT`/`NOBC`, carrying native RDNA2 **gfx1013** programs plus
PSV0 binding metadata, all inside `shaders.rpf`.

## What it is for

`shaders.rpf` is not a normal resource archive. Its entries are shader
**wrappers**: a length-prefixed name, a record-class marker, four wrapper words,
a raw DEFLATE stream, and a 12-byte footer. Inflating the stream yields a
standard `DXBC` container with the usual parts (`SFI0`, `ISG1`, `OSG1`, `PSV0`,
`HASH`, `DXIL`, `PRIV`), but the `DXIL` part’s bitcode slot is **not LLVM
bitcode**. Immediately after the 24-byte DXIL header sits `XDAT` (descriptor
table + native code); the bitcode offset at the end points at a four-byte
`NOBC` marker. That is why a desktop DXC or disassembler rejects the blob and
why the project had to decode the console ISA itself.

Three separate layers are often conflated:

1. **Container**: wrapper, DXBC, parts, XDAT descriptors, XBCH/zlib, FSSM.
   Decoded.
2. **Instruction decode**: RDNA2 gfx1013 words to instructions. Decoded for all
   2,559 unique compute programs with zero unknown reachable words.
3. **Translation**: 46/2,559 compute programs produce strict HLSL.
   27 match the interpreter on RTX 3060, 26 on WARP, and one VS/PS pair
   matches on both. [Differential proof](06-shaders.md)

Decode coverage is **not** translation coverage. The decoder can name every
reachable word in the compute corpus; the translator still refuses most
programs because it does not model the resource, sampler, LDS, FP-mode or
control-flow semantics those words imply.

## Byte layout

Offsets are relative to the start of the structure named in each block. All
values little-endian.

### Wrapper

```layout
title: Shader wrapper
size: "L + 18 + stored_size"
fields:
  - {at: 0x00, size: 1, type: u8, name: name_length, level: proven, note: "L; includes the NUL"}
  - {at: 0x01, size: "L - 1", type: "char[]", name: name, level: proven, note: "<module>:<Program>_<variant8>_Wrapped or <Program>_<variant8>_Wrapped"}
  - {at: "L", size: 1, type: u8, name: nul, value: "0", level: proven}
  - {at: "L + 1", size: 1, type: u8, name: marker, level: proven, note: "0x32, 0x41, 0x3C, 0x40 or 0x42; five record classes"}
  - {at: "L + 2", size: 4, type: u32le, name: stored_size, level: proven, note: "equals the repeated size word; spans the DEFLATE stream plus the 12-byte footer"}
  - {at: "L + 6", size: 4, type: u32le, name: wrapper_word, value: "0x000DDCE7", level: proven}
  - {at: "L + 10", size: 4, type: u32le, name: repeated_size, level: proven, note: "equals stored_size"}
  - {at: "L + 14", size: 4, type: u32le, name: decoded_size, level: proven}
  - {at: "L + 18", size: "stored_size - 12", type: "deflate stream", name: deflate, level: proven, note: "raw DEFLATE, wbits=-15; no zlib header"}
  - {at: "L + 18 + stored_size - 12", size: 12, type: "u8[12]", name: footer, level: unknown, note: "opaque; validated only by length"}
```

The wrapper name is the only plaintext link from a material effect or engine
module to a program. The `_<variant8>` suffix distinguishes same-named
programs; it is not a hash of the code.

### DXBC container

```layout
title: DXBC container
size: "0x20 + 4*part_count + parts"
fields:
  - {at: 0x00, size: 4, type: "char[4]", name: magic, value: "DXBC", level: proven}
  - {at: 0x04, size: 16, type: "u8[16]", name: checksum, level: unknown, note: "not verified by the audit"}
  - {at: 0x14, size: 2, type: u16le, name: major, value: "1", level: proven}
  - {at: 0x16, size: 2, type: u16le, name: minor, value: "0", level: proven}
  - {at: 0x18, size: 4, type: u32le, name: size, level: proven, note: "equals the inflated container length"}
  - {at: 0x1C, size: 4, type: u32le, name: part_count, level: proven, note: "non-zero"}
  - {at: 0x20, size: "4 * part_count", type: "u32le[]", name: part_offsets, level: proven, note: "strictly increasing; first >= 0x20 + 4*count"}
  - {at: "part_offset", size: 4, type: "char[4]", name: part_tag, level: proven, note: "SFI0, ISG1, OSG1, PSV0, HASH, DXIL, PRIV observed"}
  - {at: "part_offset + 4", size: 4, type: u32le, name: part_length, level: proven}
  - {at: "part_offset + 8", size: part_length, type: "u8[]", name: part_payload, level: observed, note: "DXIL is the one this page follows; PSV0 is decoded separately"}
```

### DXIL part and XDAT

The `DXIL` part begins with a 24-byte program header. For this build the bitcode
span starts with `XDAT`, not `BC C0 DE`.

```layout
title: DXIL part with XDAT/NOBC
size: "24 + xdat_bytes + 4"
fields:
  - {at: 0x00, size: 4, type: u32le, name: version, level: proven, note: "stage in bits 16..31; profile in bits 4..7 and 0..3"}
  - {at: 0x04, size: 4, type: u32le, name: program_words, level: proven, note: "program_words * 4 == part length"}
  - {at: 0x08, size: 4, type: "char[4]", name: dxil_magic, value: "DXIL", level: proven}
  - {at: 0x0C, size: 4, type: u32le, name: unknown_0c, level: unknown}
  - {at: 0x10, size: 4, type: u32le, name: bitcode_offset, level: proven, note: "relative to part+8; points at the trailing NOBC placeholder, not at XDAT; >= 24"}
  - {at: 0x14, size: 4, type: u32le, name: bitcode_size, value: "4", level: proven, note: "the NOBC marker"}
  - {at: 0x18, size: 4, type: "char[4]", name: xdat_magic, value: "XDAT", level: proven, note: "fixed at part+24, immediately after the 24-byte header; XDAT spans to the NOBC at part end"}
  - {at: 0x1C, size: 4, type: u32le, name: descriptor_count, level: proven, note: "3 or 4 only"}
  - {at: 0x20, size: 4, type: u32le, name: unknown_20, level: unknown}
  - {at: 0x24, size: "12 * descriptor_count", type: "descriptor[]", name: descriptors, level: proven, note: "{u32 type, u32 offset_from_DXIL_start, u32 length}; types 0x12, 0x0D, 7"}
  - {at: "last_descriptor_end", size: "0..3", type: "u8[]", name: alignment_padding, value: "zero", level: proven, note: "sections are 4-byte aligned"}
  - {at: "part + 8 + bitcode_offset", size: 4, type: "char[4]", name: nobc, value: "NOBC", level: proven, note: "last 4 bytes of the part; not LLVM bitcode"}
```

Descriptor semantics:

| Type | Payload | Meaning |
|---:|---|---|
| `0x12` | 16 bytes | program fingerprint; used to group stages |
| `0x0D` | XBCH block | one native program |
| `7` | 28 bytes | final descriptor at the end of the XDAT span |

A descriptor count of 4 means one `0x12` fingerprint, two `0x0D` programs and
the final `7`; this is the two-program vertex case (195 containers).

### XBCH and FSSM

```layout
title: XBCH block
size: "24 + stored"
fields:
  - {at: 0x00, size: 4, type: "char[4]", name: magic, value: "XBCH", level: proven}
  - {at: 0x04, size: 4, type: u32le, name: codec, value: "3", level: proven}
  - {at: 0x08, size: 8, type: u64le, name: stored, level: proven, note: "equals block length - 24"}
  - {at: 0x10, size: 8, type: u64le, name: expanded, level: proven, note: "0x100 .. 8 MiB; FSSM size"}
  - {at: 0x18, size: stored, type: "zlib stream", name: deflate, level: proven, note: "standard zlib, not raw DEFLATE"}
```

```layout
title: FSSM block
size: expanded
fields:
  - {at: 0x00, size: 4, type: "char[4]", name: magic, value: "FSSM", level: proven}
  - {at: 0x04, size: 4, type: u32le, name: version, value: "0x101", level: proven}
  - {at: 0x08, size: 8, type: u64le, name: declared, level: proven, note: "declared + 16 == expanded; the last 16 bytes are a trailer outside the declared size"}
  - {at: 0x10, size: "0xB0", type: "u8[0xB0]", name: body_unknown, level: unknown, note: "metadata; partially decoded, see ABI facts"}
  - {at: 0xC0, size: 8, type: u64le, name: region_offset, level: proven, note: ">= 0x100; 4-byte aligned"}
  - {at: 0xC8, size: 8, type: u64le, name: region_size, level: proven}
  - {at: 0xD0, size: 24, type: "u8[24]", name: unknown_d0, level: unknown}
  - {at: 0xE8, size: 8, type: u64le, name: following, level: proven, note: "region end, or 0xDEADBEEFDEADBEEF when absent"}
  - {at: 0xF0, size: "declared - 0xF0", type: "u8[]", name: remainder, level: unknown}
  - {at: "declared", size: 16, type: "u8[16]", name: trailer, level: unknown}
```

The code region begins at `region_offset`:

```layout
title: FSSM code region
size: region_size
fields:
  - {at: 0x00, size: 16, type: "u8[16]", name: region_header, level: unknown, note: "region metadata"}
  - {at: 0x10, size: 24, type: "u8[24]", name: prefix, level: unknown, note: "two 12-byte marker shapes; bytes 2..3 and 14..15 are 0x80 0xD5; purpose open"}
  - {at: 0x28, size: "code_len", type: "u32le[]", name: instructions, level: proven, note: "first bytes 03 00 A0 BF or 04 21 84 BE; span 4-byte aligned"}
  - {at: "code_end - 4*k", size: "4*k", type: "u8[4]", name: code_end_padding, value: "00 00 9F BF", level: proven, note: "s_code_end byte pattern, trimmed"}
```

The instruction span must contain an aligned `s_endpgm` (bytes `00 00 81 BF`). The
first-instruction constants and the `0x80D5` prefix markers are the audit’s
validity gates; a random 1,024-byte control decoded 592 bytes and contained zero
`s_endpgm` instructions.

### PSV0

`PSV0` is a normal DXBC part, not an XDAT descriptor. Its field order follows
DXC’s `PSVResourceBindInfo0/1`.

```layout
title: PSV0 binding table
size: part_length
fields:
  - {at: 0x00, size: 4, type: u32le, name: runtime_size, level: proven, note: "24 .. part_length - 8"}
  - {at: 0x04, size: runtime_size, type: "u8[]", name: runtime_info, level: observed, note: "for compute, numthreads at +0x28 when runtime_size >= 48"}
  - {at: "4 + runtime_size", size: 4, type: u32le, name: binding_count, level: proven}
  - {at: "8 + runtime_size", size: 4, type: u32le, name: binding_stride, level: proven, note: "16 or 24"}
  - {at: "12 + runtime_size", size: "binding_count * binding_stride", type: "binding[]", name: bindings, level: proven, note: "ResType, Space, LowerBound, UpperBound, ResKind, ResFlags; 16-byte form omits the last two"}
```

There is **no register-name field**: a binding is an inclusive register range in
one register space. Tools label rows by D3D register (`b0`, `t37`, `s8`, `u27`,
…) from the range, but the stored payload is space/register/count.

## What the dump contains

`shaders.rpf` is 411,695,600 B and holds one archive with 3 files.

The full XDAT index covers **26,503 wrappers** and **26,698 native programs**:

| Record class | Marker | Wrappers | Observed contents |
|---|---:|---:|---|
| `2` | `0x32` | 15,432 | engine-wide passes and subsystem modules; the original audit’s set |
| `A` | `0x41` | 10,471 | effect-scoped `CS_RaytracingResolve`; one module per material effect |
| `<` | `0x3C` | 444 | multistage terrain/uber/cable records |
| `@` | `0x40` | 152 | shadow / reveal passes |
| `B` | `0x42` | 4 | `smh_sim_N` compute |

The 195 containers with two native programs are vertex records; that is why
26,698 = 26,503 + 195. Descriptor counts are 3 for 26,308 containers and 4 for
195.

Profile census by container:

| Profile | Containers |
|---|---:|
| Pixel `ps_6_6` | 12,101 |
| Mesh `ms_6_6` | 9,282 |
| Compute `cs_6_6` | 2,689 |
| Vertex `vs_6_6` | 2,236 |
| Geometry `gs_6_6` | 195 |

The original marker-`2` audit validated **15,432** wrappers, 114,214,077 stored
bytes, 127,565,420 decoded bytes, 15,339 unique payload SHA-256 values, 159
records without a unique name, 228,914 PSV0 binding rows, zero overlaps and zero
rejects. The extended index adds the other 11,071 wrappers.

Native-code totals: 241,877,760 code bytes, 15,110 distinct code SHA-256 values,
6,280 distinct XDAT fingerprints, 432,428,338 FSSM bytes. Fingerprint groups:
1,071 compute; 3,433 mesh+pixel; 1,026 pixel+vertex; 195 vertex+geometry+pixel;
504 mesh; 38 mesh+vertex+pixel; 13 vertex.

Stage compatibility is checked independently of the fingerprint: all 195
geometry groups have exact vertex-output → geometry-input agreement on semantic
name, index, component type, register and mask; all 301 pixel candidates pass a
geometry-output subset check excluding rasterizer inputs. That leaves multiple
pixel candidates in 44 groups.

The material → shader chain is joined for at least three drawables. Example:
`ptfx_model_debris_paper_food_cardboard_01.#dr` → effect
`standard_inst_dynamictint` → `standard_inst_dynamictint:CS_RaytracingResolve_b1139868_Wrapped`
at `shaders.rpf@0xe6f0f1b`, `cs_6_6`, thread group 32×1×1, 63,828 decoded bytes,
94 PSV0 ranges (76 SRV, 9 CBV, 8 sampler, 1 UAV). The archive stores the
effect-scoped compute resolve pass but **not** the raster VS/PS for that
material; the raster passes are marker `2` and carry no effect name.

## Decoded vs open

| Layer | State | Evidence / smallest decisive next experiment |
|---|---|---|
| Wrapper framing and five marker classes | proven | 26,503/26,503 parse; sizes, repeated word and DEFLATE end checks |
| DXBC parts and XDAT descriptors | proven | 26,503/26,503; descriptor counts 3/4 only; zero rejects |
| XBCH/FSSM and code-region extraction | proven | all nested zlib checksums and sizes; aligned `s_endpgm` in every program |
| PSV0 binding table | proven | 228,914 rows; 120/120 cross-check against an independent decoder |
| RDNA2 ISA target = gfx1013 | proven | 2,559/2,559 unique compute programs with zero unknown reachable words; 122/122 probe |
| Instruction decode of all stages | proven for indexed entry programs | 15,110/15,110 unique entries across VS, PS, CS, GS and mesh agree with LLVM 17.0.6 on gfx1013 through the first `s_endpgm` |
| Whole-program translation to HLSL | **partial** | 56/2,559 strict compute translations, 46 GPU-proven compute programs, and one verified raster pair |
| Raster (VS/PS) translation | **partial** | One shipped pair is verified. General material→raster selection remains open |
| Material variant selection | **open** | Three same-named `standard_inst_dynamictint` programs differ in PSV0 ranges/UAVs; nothing stored chooses one. Needs the runtime selection rule |
| Multi-resource descriptor-table layout | **open / awaiting EXE** | Only one SRV + one CBV + one UAV are modelled; same-role ambiguity is refused. Needs the runtime T#/V# table layout |
| Image format per binding | **awaiting EXE** | Format lives in the runtime T# descriptor the title builds; the shader cannot see it |
| Dispatch sizes and pass selection | **awaiting EXE** | Engine code, not in the archive |
| Two-program vertex selection rule | **open** | 195 containers store two programs; which one is used is not established |
| FSSM prefix / region header | **open** | Two 12-byte marker shapes are constant; purpose unknown |

### Why gfx1030 is wrong

The first pass guessed the console ISA from two shaders and used LLVM 17 on
`gfx1030`. It decoded 563,880 of 566,188 bytes (99.59 %) across 70 programs and
56 programs completely. That was a **subset** and the wrong target. A 120-program
target probe gives:

| Target | Reachable words LLVM cannot decode | Programs fully decoded |
|---|---:|---:|
| `gfx1010` | 173 | 121/122 |
| `gfx1011` | 169 | 121/122 |
| `gfx1012` | 169 | 121/122 |
| **`gfx1013`** | **0** | **122/122** |
| `gfx1030` | 4,220 | 53/122 |
| `gfx1031` | 4,220 | 53/122 |
| `gfx1036` | 4,220 | 53/122 |
| `gfx1100` | 158,643 | 14/122 |

The full compute corpus rebuilt with gfx1013 has **0 reachable unknown words in
all 2,559 programs**. On words both targets decode, gfx1013 and gfx1030 agree on
99.893 % of text; the only difference is LLVM’s rename `v_fma_legacy_f32`
(gfx1030) → `v_mad_legacy_f32` (gfx1013), the same encoding and semantics. What
gfx1030 rejected is exactly the gfx10.1 MAD/MAC family: `v_mac_f32_e32` (VOP2
0x1f), `v_madmk_f32` (0x20), `v_madak_f32` (0x21), `v_mad_f32` (VOP3 0x141) and
`v_mac_f32_e64` (VOP3 0x11f). `SOPK 0x15` is `s_setreg_imm32_b32`, not an ISA
mismatch.

### Translation coverage

The strict translator produces HLSL for 56 of 2,559 compute programs.
The Xbox instruction stream runs in the CPU reference interpreter and the
HLSL compiles to DXIL for D3D12. The differential harness compares their
readbacks. The largest first-refusal classes in the promoted census are
the exact `v_cos_f32` and `v_sin_f32` semantics, followed by descriptor-table
role ambiguity.

### ABI facts from the shipped file

These are decoded, not guessed:

* FSSM `+0x138` holds `COMPUTE_PGM_RSRC2 = 0x98A`: 5 user SGPRs, workgroup X/Y
  in s5/s6, 2D thread IDs in v0/v1.
* The next word equals PSV0’s `numthreads.x` (1 and 8 in the first samples).
* The program fetches an 8-dword image descriptor through a 32-bit pointer in
  user SGPR s4 (or s5); the high half is forced to 0, so console descriptor
  tables live in the low 4 GiB of GPU address space.
* That fetch maps to the single PSV0 UAV (`u13 space1` / `u17 space1`,
  `Texture2D`). A static binding covers it; unmapped cases are refused.


## Open questions

:::open[Can the translator cover the remaining 2,546 compute programs?]
The blockers are subsystems, not single opcodes: FP/denorm modes (1,148), MUBUF
(323), hardware reciprocal/rsqrt (245), image/sampler variants (156), LDS
(108). The smallest next step is the T# descriptor layout plus one MUBUF
program with a synthetic buffer, checked GPU-against-interpreter the same way
as the 13.
:::

:::open[Where is the raster VS/PS for a material?]
Every effect-scoped stored program is a `CS_RaytracingResolve`; the marker-`2`
raster passes carry no effect name. A graphics PSO cannot be assembled from
`shaders.rpf` alone. The next test is a material/pass selection record in a
drawable or in the EXE, not a name search.
:::

:::open[Which of three same-named programs does a material use?]
`standard_inst_dynamictint` has three stored variants with 94/98/34 PSV0 ranges
and 1/3/5 UAVs. The current ranking uses `single_write_target` and
`binding_overlap`, which is the weakest link. A runtime capture or the engine’s
variant-selection rule would settle it.
:::

:::open[What is the descriptor-table layout for multi-resource programs?]
Only one SRV + one CBV + one UAV are modelled; same-role ambiguity is refused.
The runtime T#/V# table layout is needed, and the FSSM per-binding records
(register 13/17 next to value 4) are only partially decoded.
:::

:::open[What are the FSSM region header and 24-byte prefix?]
All programs share a 16-byte region header and a 24-byte prefix with two
12-byte marker shapes (`0x80D5` at +2 and +14). Their purpose and the
two-program vertex selection rule are not established. Compare a vertex
container that stores two programs against its two XBCH blocks.
:::

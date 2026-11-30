# World placement records

The readable world/scene placement family in GTA VI: a 64-byte PSIN record that
carries a handle, a world position, Euler rotation and an archetype/name hash.

Why it matters: this is the only placement family in the dump that decodes end
to end today. A port can stream and map these records (position, heading,
archetype hash) without touching the encrypted RPF9 TOC. The static
`_instance_placement.rpf` packets named by the game are a separate, still
unread family - see §8.

World maps are available as aggregate points and cells; no assets are included.

---

## 1. Verdict

| Question | Answer | Confidence |
|---|---|---|
| Is there a readable placement record? | yes, 64 bytes at 16-byte stride inside PSIN v265 tag blocks | **proven** |
| Where? | `pack/story000/story000_script.rpf`, 2,309 PSIN documents (2,017 with records) | **proven** |
| How many? | **97,504** records; 48,846 tail-zero + 48,658 with a 64-bit id | **proven** |
| Position / rotation | world metres Z-up / Euler radians; 97,504/97,504 bit-exact duplicate lanes | **proven** fields, **observed** semantics |
| Archetype hash | `joaat(lowercase name)`, seed 0; 175/6,568 hashes resolve | **proven** for the 175 |
| What is placed | 109 vehicle models (863 rows) + 66 character/scene names (2,563 rows) | **observed** (exact hash equality) |
| Placement → drawable | **0** of 692 decoded model hashes; no edge claimed | **negative** |
| Static world map packets | 53 `*_instance_placement.rpf` names exist; TOC encrypted; no 64-byte array in the first 8 entries of 2,038 nested archives | **blocked** |

## 2. Where the records are

| Property | Value | Evidence |
|---|---|---|
| Archive | `pack/story000/story000_script.rpf`, 78,023,728 B | path + size |
| Working corpus | 2,309 PSIN files, 72.2 MB | 2,309 parsed |
| Duplicate copy | same 2,309 documents, same 97,504 records | counts, same hashes |
| Container | `PSIN`, tag table of 16-byte `{u32 tag,u32 size,u64 0xAA…}` cells | proven by table end + block walk |
| Documents with records | 2,017 / 2,309 | census |
| Records per document | 1 … 4,048; median 11, mean 48.3 | census |
| Distinct tags | 25 (`0x105`…`0x11d`) | census |

The tag table is followed by blocks at 16-byte alignment; a block is
`tag → [body, body+size)`. The placement records are 16-byte-strided 64-byte
windows inside those bodies, not at fixed offsets.

Provenance caveat: the 2,309 extracted PSIN documents are the working corpus.
The `story000_script.rpf` entry→document carving step is inherited from the
`script-bundles` track and was not re-derived here; a port starting from the
package alone still needs it.

## 3. Record layout

```layout
title: GTA VI PSIN placement record
size: 0x40
fields:
  - {at: 0x00, size: 4, type: u32le, name: handle, level: proven, note: "11,111 distinct in variant A; repeats at +0x30"}
  - {at: 0x04, size: 12, type: "u8[12]", name: zero, value: "all zero", level: proven, note: "97,504/97,504"}
  - {at: 0x10, size: 4, type: f32le, name: position_x, level: proven, note: "world metres"}
  - {at: 0x14, size: 4, type: f32le, name: position_y, level: proven, note: "world metres"}
  - {at: 0x18, size: 4, type: f32le, name: position_z, level: proven, note: "world metres, Z-up"}
  - {at: 0x1c, size: 4, type: f32le, name: position_x_dup, level: proven, note: "bit-equal to +0x10 in 97,504/97,504"}
  - {at: 0x20, size: 4, type: f32le, name: rotation_x, level: observed, note: "radians; one value is exactly 2*pi"}
  - {at: 0x24, size: 4, type: f32le, name: rotation_y, level: observed}
  - {at: 0x28, size: 4, type: f32le, name: rotation_z, level: observed, note: "yaw-like; range -5.249..7.191, unnormalised"}
  - {at: 0x2c, size: 4, type: f32le, name: rotation_x_dup, level: proven, note: "bit-equal to +0x20 in 97,504/97,504"}
  - {at: 0x30, size: 4, type: u32le, name: handle_repeat, level: proven, note: "equals +0x00 in 97,504/97,504"}
  - {at: 0x34, size: 4, type: u32le, name: archetype_hash, level: proven, note: "joaat(lowercase name), seed 0; 175 literal names resolve"}
  - {at: 0x38, size: 4, type: u32le, name: id_lo, level: observed, note: "0 in variant A; 2,662 distinct 64-bit ids in variant B"}
  - {at: 0x3c, size: 4, type: u32le, name: id_hi, level: observed, note: "pairs 1:1 with id_lo in 2,661/2,662 ids"}
```

**Variants.** Eight bytes at `+0x38/+0x3c` split the family in half:

* **A** (48,846 rows): both words zero. Carries a handle and archetype hash.
* **B** (48,658 rows): the two words form a 64-bit id. Across 2,662 ids the
  halves are 1:1 (one `id_hi` has two `id_lo`s), 999 ids appear in more than one
  document, 75 ids appear with more than one archetype hash and 1,620 with more
  than one position. The id is not a joaat name and is not a drawable hash.
  It is a persistent scene/entity identifier - **observed**, not decoded.

**Coordinate frame.** The position field is GTA world metres, Z-up. The whole
set spans X −17,618.7…7,120.6, Y −9,033.7…17,438.0, Z −506.2…1,560.0. The
distribution clusters on the counties and cities in
the map labels (Vice City at X −979, Y 564; Vice Beach at
X 1,272, Y 1,182; Port Gellhorn at X −6,564, Y 3,960), so the frame is the same
one the map labels use - **observed**, not fitted. Only 7 rows (0.01 %) lie outside the
narrower bbox the prior track saw (4 documents, 4 hashes); they include the
X −17,618.7 and Z 1,560 extremes and are flagged as possible off-map/interior
scenes. They do not move the density map.

**Rotation.** One stored value equals `2*pi` to 1e-6, 10,049 rows exceed `pi`
in magnitude, and the three lanes are not normalised to `[-pi,pi]`. That rules
out a degrees field and is consistent with unnormalised Euler radians (GTA V
`ymap` convention). The axis order is **inferred**; nothing in the record
proves XYZ vs ZYX.

## 4. Gates and validation

Every gate is structural; none uses the hash or a name.

| Gate | Pass | Scope |
|---|---:|---|
| `g1` handle non-zero, not `0xAAAAAAAA` | 1,744,761 | 3,213,608 candidate 16-byte offsets |
| `g2` `+0x30 == +0x00` | 211,794 | cumulative |
| `g3` bytes `+0x04..+0x0F` all zero | 190,553 | cumulative |
| `g4` hash at `+0x34` non-zero, not `0xFFFFFFFF` | 101,238 | cumulative |
| `g5` eight floats finite, `|v| <= 20,000` | 101,238 | cumulative |
| `g6` `pos.x == pos.x@+0x1c`, `rot.x == rot.x@+0x2c`, `|x| > 50` or `|y| > 50` | **97,504** | cumulative |
| stride/containment | 97,504 | 16-byte stride, inside a PSIN tag block |
| bit-exact duplicate lanes | 97,504 / 97,504 | position and rotation |

`g5` adds no rejection after `g4` in this corpus; the decisive gates are `g2`,
`g3` and `g6`. `g6` rejects 3,734 candidates that pass `g4` (the duplicate-lane
test is the strong one).

**Held-out.** Documents split by sorted filename parity, not fitted on either
half:

| Split | All docs | Docs with records | Records | Distinct hashes | Linked hashes | Linked rows |
|---|---:|---:|---:|---:|---:|---:|
| calibration (even) | 1,155 | 1,007 | 50,315 | 4,147 | 138 (3.33 %) | 1,943 (3.86 %) |
| held-out (odd) | 1,154 | 1,010 | 47,189 | 4,249 | 132 (3.11 %) | 1,483 (3.14 %) |

The gates pass 100 % on both halves. The hash rule was applied unchanged; its
precision is 100 % by construction (a name is emitted only when `joaat(name)`
equals the stored word), so the meaningful number is coverage. Held-out and
calibration coverage differ by 0.22 percentage points, which is what a real
name domain looks like rather than a list fitted to one half.

**Negative controls.** On a 200-document sample, moving the record start by
`+4` or `−4` bytes yields **0** records. The seeded variant
`joaat(init = 0xC3CCF6AD)` yields **0** matches over the whole name pool; the
handle `+0x00` used as a hash yields **0**.

## 5. What is placed

| Quantity | Count | Scope |
|---|---:|---|
| Records | 97,504 | 2,309 PSIN docs |
| Distinct signatures (`handle,pos,rot,hash`) | **40,140** | 41.2 % of rows |
| Extra rows beyond one per signature | 57,364 | 55,354 within a document, 2,010 across documents |
| Distinct handles | 24,694 | 11,111 in variant A, 13,611 in variant B |
| Distinct archetype hashes | 6,568 | 6,393 unlinked, 175 linked |
| Tag families | 25 | `0x105`…`0x11d` |

Top tags by rows: `0x10e` 14,098; `0x10f` 13,970; `0x10d` 12,752; `0x110`
12,009; `0x10c` 8,961; `0x10b` 8,379; `0x111` 7,638. The tag is a block type,
not decoded; tag does not select variant A/B (both occur in every top tag).

Top linked archetypes: `SEASHARK` 116, `ALLANDER` 80, `SANCHEZ` 60, `TOROS` 45,
`ANIMUS` 40, `BOGAN` 35; cast names: `Raul` 171, `Nate` 136, `Karim` 135,
`Andrea` 131, `Cal` 124. The single largest hash (`0xac795f4d`, 1,437 rows) is
unlinked and appears in 70 documents.

Duplicate structure matters for "how many": 58.8 % of rows repeat an identical
signature. The repeats are mostly within one document (55,354) - the same
scene record written many times - with a smaller cross-document set (2,010).
A port that streams rows will draw the same object many times; a port that
streams signatures gets 40,140 instances. This is a data property, not a parser
artefact: all duplicate lanes are bit-exact.

## 6. Name join

The hash is unseeded Jenkins one-at-a-time over the ASCII-lowercased name,
compared by exact equality.

| Pool | Names | Hashes | Distinct hits | Rows | Random expectation |
|---|---:|---:|---:|---:|---:|
| `lsns-names` (ASCII, distinct) | 128,203 | 121,616 | 175 | 3,426 | 0.19 |
| `gta6.db names` | 182,289 | 173,644 | 175 | 3,426 | 0.27 |
| `gta6.db entities` | 723 | 723 | 109 | 863 | ~0 |
| GXT text | 160,553 | 159,010 | 116 | 3,121 | 0.24 |
| **union** | - | - | **175** | **3,426** | 0.19 |

The union is 175 hashes / 3,426 rows = **2.66 % of distinct hashes, 3.51 % of
rows**. The enrichment over chance is ~940× for the largest pool. No GXT-only
match exists: every one of the 175 is also in `lsns-names` or `gta6.db`, so no
common-word GXT hit was promoted. Non-ASCII Latin-1 lines were not hashed and
add no hits.

Breakdown of the 175:

* **109 vehicle model names**, 863 rows. All 109 are `kind = vehicle` in
  `gta6.db`; the top is `SEASHARK` (116). This is the only explicit metadata
  edge: `hash → gta6.db entities.name → class vehicle`, with no drawable body.
* **66 character/scene names**, 2,563 rows. 60 are plausible character names
  (`Jason`, `Lucia`, `Raul`, `Mandy`, …); 6 are ambiguous literals (`Contact`,
  `Wheelchair`, `DWNPLY`, `busybody_neighbour`, `Rosebud`, `eJ`). They are
  exact hash matches, but their semantic role (ped archetype vs scenario vs
  prop) is **inferred**.
* **6,393 hashes, 94,078 rows remain unlinked.** They are not in any name pool
  in the dump.

**Rejected matches.** No substring or fuzzy matching is used. Seeded joaat,
handle-as-hash, and GXT-only candidates were tested and rejected as above. The
`gta6.db` vehicle names are uppercase in the table; `joaat` lowercases, so
`SEASHARK` and `seashark` are the same key.

**Drawable join: negative.** There is **no** placement hash in the 692 distinct
model hashes decoded by the world-join track, none in the 273 named model
hashes, and none in the 283 texture names. `placement → drawable` remains an
open edge. The vehicle/character matches prove the *name domain* is correct;
they do not prove a `.dr` body.

## 7. Map


Coordinate range and density:

| Property | Value |
|---|---|
| X | −17,618.7 … 7,120.6 m (24,739 m) |
| Y | −9,033.7 … 17,438.0 m (26,472 m) |
| Z | −506.2 … 1,560.0 m; median 4.8, p95 53.8, p99 184.3 |
| 500 m cells | 531 occupied of 2,805; max 3,531; mean 183.6 per occupied cell |
| 4 km tiles | 23 occupied; top `n00_w01` 22,029, `s01_w01` 21,358, `n00_e00` 13,743 |

The distribution is not uniform: the city core (X −2…2 km, Y −1…2 km) has the
highest cell counts, with secondary clusters at Port Gellhorn, Key Lento and the
northern counties. The 53 shipped terrain tile names
(`n01_e01_n04_e04` …) imply a 4-unit grid; the observed map spans about 20 such
units, i.e. ~1.24 km per unit and a ~4.9 km tile. That scale is **inferred**
from the coordinate range and the tile names, not stored.

Local spacing is much finer than a streaming cell: over the 40,140 unique
signatures the median nearest-neighbour distance is **1.3 m** (p90 7.5 m, p99
54.9 m); over all rows the median is 0 because of bit-exact repeats. These are
scene clusters, so 500 m / 4 km cells are a visualisation and terrain-streaming
scale, not the spacing of the records themselves.

Nearest-label assignment is a convenience, not a claim: `Tequesta` 4,988,
`Port Gellhorn` 4,297, `Tequesta Retreat` 4,211, `Oldby Island` 3,944,
`Ocean Beach` 3,929, `Crosstown` 3,770. A point is assigned to the nearest
`places.tsv` anchor in XY; county boundaries are not decoded.

## 8. Static world map packets (blocked)

The dump names a second, static placement family:

```text
platform:/levels/americas/map/terrain/<tile>/<tile>_instance_placement.rpf
```

There are 53 `<tile>` names in the placement archive (a 4×4 grid from
`n01…` to `s17…`), one `_instance_placement.rpf` each. The tile list also has an
`occlusion` entry, which is not an instance-placement packet. These are the packets a
port would stream for static props/buildings, as distinct from the PSIN scene
records above.

What was measured:

* A full `9FPR` scan of `levels.rpf` (76.16 GB) found **2,038** valid headers
  including the root, i.e. **2,037 nested** headers against **2,078 declared
  files**. The 41-file difference is declared files that are not nested RPF
  headers or lie outside the scan's validation; it is not a claim of complete
  enumeration.
* The nested TOC is encrypted (same blocker as `rpf9.md`). There is no name
  field, and the 64-bit archive id is not a hash of the 2,559 candidate level
  paths tested (joaat, FNV-1a 32/64, MurmurHash64A, xxHash64, MD5/SHA-1/SHA-256
  truncations, 12,480 path variants: 0 hits).
* For every one of the 2,038 archives, the first 8 carved entries (bounded to
  2 MiB) were tested for the 64-byte PSIN record and the 0x60-byte quaternion
  entity record. **0** archives contained the 64-byte family; **5** contained
  4-12 quaternion-aligned windows, all in `0DRP` bodies and all plausibly
  vertex data, not placements.
* No ROM-wide evidence of a readable static placement array was found in the
  sampled `levels.rpf` windows either (300 carved bodies).

So the negative is precise: the static family is *named* but not decoded. It is
not claimed absent, and it is not claimed complete.

## 9. Open questions

:::open[Do the `_instance_placement.rpf` packets use the same 64-byte record?]
The 53 archives are named but their TOC is encrypted. Experiment: identify one
by file count/content (small archive, 0DRP or RSC8 bodies), brute-force the
nested entry offset from the parent TOC trailer, then run the `g1..g6` parser
on every carved body. A hit would extend this page's map from scene records to
static props.
:::

:::open[Can `.ityp` archetype definitions close the 6,393 unlinked hashes?]
The 248 `.ityp` paths in `gta6.db` name the archetype dictionaries. An `.ityp`
body carries a hash→asset-name table. Experiment: locate one `.ityp` body in a
`levels.rpf` window by its string table, parse the archetype array, and join
`archetype_hash` to `assetName` by `joaat`. This is the highest-value join.
:::

:::open[What selects variant A vs B?]
Both variants occur in every top tag; A has a zero tail, B a 64-bit id. The id
is 1:1 across its halves and repeats across documents, but its semantic is
unknown. Experiment: correlate id presence with document purpose
(mission vs ambient) and with the tag block's other arrays.
:::

:::open[What is the Euler order?]
One lane behaves like yaw and the range exceeds ±π. XYZ vs ZYX cannot be
distinguished from the record alone. Experiment: fit a heading to a known road
or runway direction and compare the three candidate orders.
:::

:::open[Why do 58.8 % of rows repeat a bit-exact signature?]
55,354 repeats are within one document, 2,010 across documents. Experiment:
compare a repeated document pair (`04237000.pso` … `04247000.pso`) block by
block; if the tag tables are byte-identical, these are duplicate scene
documents, not repeated instances.
:::

## Related

- [Scripts and PSIN](13-scripts.md)
- [RPF9](01-rpf9.md)
- [Interiors](20-interiors.md)
* World census: [`../content/world.md`](09-map-data.md)

## Community notes

Map-metadata entities with an archetype -> drawable link (15,412 / 92,925) are reported by the community notes; **sourced**. See [community-notes.md](19-community-notes.md).

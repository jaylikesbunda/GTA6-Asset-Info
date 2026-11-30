# `hash32` / joaat

Purpose: the 32-bit title hash stored in every `music.dat` title record, the
exact Jenkins one-at-a-time variant that produces it, and its relationship to
the unseeded `joaat` used everywhere else.

Status: **live / proven**. 804 of 804 stored records verify from the title alone.

## 1. What it is for

`music.dat` stores a 32-bit key beside every title and uses it in three sorted
`(hash, record_offset)` indexes and a `(hash, count)` table. It is a
domain-separated name hash: the engine can look up a title by hashing its text
without storing an index keyed by string. The same file also stores the
unseeded `joaat(title)` in AWC stream ids, which is why the two never coincide.

## 2. Algorithm

```c
uint32_t title_hash32(const char *title) {
    uint32_t h = 0xC3CCF6ADu;
    for (const uint8_t *p = (const uint8_t *)title; *p; ++p) {
        uint32_t c = *p;
        if (c >= 'A' && c <= 'Z') c += 32;   /* ASCII fold */
        if (c == '\\') c = '/';              /* RAGE path fold */
        h = (h + (int8_t)c) * 1025u;         /* 32-bit wrap */
        h ^= h >> 6;
    }
    h *= 9u;
    h ^= h >> 11;
    return h * 32769u;
}
```

Python equivalent:

```python
def title_hash32(title):
    h = 0xC3CCF6AD
    for b in title.encode("ascii").lower():
        h = ((h + b) * 1025) & 0xFFFFFFFF
        h ^= h >> 6
    h = (h * 9) & 0xFFFFFFFF
    h ^= h >> 11
    return (h * 32769) & 0xFFFFFFFF
```

Vectors: `title_hash32("JOHA") == 0xACDB6CA9`,
`title_hash32("ASSANSSAN") == 0x7BD621A0`,
`title_hash32("X") == 0x61C51343`, `title_hash32("I") == 0xB6F2BD9D`.

The ASCII fold is part of the algorithm, not a normalisation accident: 16 stored
titles contain lowercase letters and 9 are entirely lowercase. Without the fold,
the same seed matches only 9/804.

The C reference adds `(int8_t)c`; all stored titles are ASCII, so the Python
unsigned form and the C signed form agree on every record.

## 3. Byte layout

Every title is a type-`0x0C` record in the `music.dat` tree.

```layout
title: music.dat title record (type 0x0C)
size: 0x64 + 8 * credit_count
fields:
  - {at: 0x00, size: 4, type: u32le, name: tag, value: 0xAAAAAA0C, level: proven, note: "byte order 0C AA AA AA"}
  - {at: 0x04, size: 4, type: u32le, name: f4, value: 0x000000AA, level: observed}
  - {at: 0x08, size: 4, type: u32le, name: hash32, level: proven, note: "the field this page is about"}
  - {at: 0x0C, size: 64, type: "char[64]", name: title, level: proven, note: "NUL-padded ASCII, 1-61 bytes used; 3 titles contain spaces"}
  - {at: 0x4C, size: 4, type: u32le, name: f76, value: 0, level: observed}
  - {at: 0x50, size: 8, type: u64le, name: f80, value: 0xFFFFFFFFFFFFFFFF, level: observed}
  - {at: 0x58, size: 8, type: u64le, name: f88, value: 0xFFFFFFFFFFFFFFFF, level: observed}
  - {at: 0x60, size: 4, type: u32le, name: credit_count, level: proven, note: "1..6; stride = 0x64 + 8*count"}
  - {at: 0x64, size: "8 * credit_count", type: "{u32 credit_id, u32 0}[]", name: credits, level: proven, note: "credit ids 0x160A6.. index a separate ordinal space starting at 90278; not yet joined to artist records"}
```

Record stride is `100 + 8 * count`. Observed strides: 108 (×574), 116 (×160),
124 (×48), 132 (×13), 140 (×7), 148 (×1). The two one-character titles `X` and
`I` were dropped by an early extractor that required `len >= 2`; including them
makes every transition fit.

## 4. Corpus and proof

Scope: the `audio-head-out/h002000/0074e000.bin` chunk (11,030,779 B), which is
the decompressed `audio:/config/music.dat`.

| test set | matches | scope |
|---|---:|---|
| type-`0x0C` title records | **804 / 804** | full block |
| older catalogue `music_tracks.tsv` | 802 / 802 | excludes `X`, `I` |
| one-character titles | 2 / 2 | `X` @ `0x5CE590`, `I` @ `0x5D7FC0` |
| 99 known `song_id -> title` rows | 98 / 98 (98 distinct titles) | calibration |
| remaining titles, never used to fit | 706 / 706 | held out |
| independent raw scan of every `.bin` under `audio-head-out` | 804 records | no use of `pairs.tsv` |

Distinct stored `hash32` / distinct titles: 804 / 804, zero collisions and zero
duplicates in this corpus.

**Seed recovery.** For fixed input, one-at-a-time is a composition of
invertible maps: add byte, multiply by 1025 (odd, invertible mod 2³²), xor-shift
right 6 (invertible), then `×9`, `^= h>>11`, `×32769`. Each `(title, hash32)`
pair therefore determines exactly one seed. Inverting all 804 pairs under the
ASCII fold yields a **single** seed, `0xC3CCF6AD`. Without the fold, the same
inversion yields 795 distinct seeds (the mixed-case titles diverge), which is the
control that proves the fold is real.

A random function would produce 804 different seeds with probability
`1 - 804!/2^(32*804)`; the observed agreement is `2^-25728`.

**Sweep.** 43 hash variants × 20 text transforms × 18 prefixes = **34,560 rules
/ 27,786,240 evaluations** over all 804 pairs. Only the true family reaches 804.
Every other rule above 2/804 is a degraded joaat with the same seed (raw/no fold
= 9, space→`_` = 801, alnum-only = 189, reversed = 2 because reversal is a
no-op on `X`/`I`). The expected accidental multi-hit count is
`34560 × 804 / 2^32 ≈ 0.0065`, so zero outside the family is expected.

**Not derived from another field.** 0/804 for: tag, f4, count, first credit id,
file offset, index, `joaat` of the offset in five encodings, `joaat` of
`joaat₀(title)` as decimal or LE bytes, NUL-terminated title, 64-byte NUL pad,
64-byte space pad, and unseeded joaat with the fold. `hash32` is a pure function
of the title.

## Other hash domains

* **Proven:** unseeded joaat checks 1,688/1,688 independently stored
  shader parameter enum literals and 1,062/1,062 game material effects.
  The result excludes generated schema rows that compute joaat in the
  source pipeline. Wrapper suffixes yielded zero hits in the tested set.
* **Unknown:** the 15-bit surface ID assignment. Across 4,593 candidate rules
  the best covered 8/136 IDs. The scanned material XML starts mid-document.
* **Unknown:** the name function for the 64-bit TTPF key. The sorted u32 pair
  combines as `a | (b << 32)`. Material references match 107/118 keys in the
  VFX store, while 24.4 million tested name computations yield zero hits.


## 5. Two hashes, one title

| hash | seed | input | use |
|---|---|---|---|
| `title_hash32` | `0xC3CCF6AD` | ASCII-lowercased, `\`→`/` | `music.dat` title key, three sorted indexes, `(hash,count)` table |
| `joaat` | 0 | ASCII-lowercased | AWC stream ids, PSIN field/value hashes, GXT keys, cue names, RPF-style names |

Because the seed differs, `title_hash32(title) != joaat(title)` for every title,
which is exactly the observation that produced the older "not joaat" negatives.
AWC→title resolution uses the **unseeded** value: a single-song AWC whose
secondary stream id equals `joaat(title)` resolves that title (99 distinct
titles, 101 AWCs including one id-bridge).

Seed and literal prefix are interchangeable for this algorithm: hashing a prefix
`P` from seed `s` equals hashing the bare title from `G(P, s)`. A
meet-in-the-middle search over `[a-z0-9_/.-]` up to 8 characters returns only the
4-character `mci_`, a 1-in-1600 coincidence, not a word. The minimal description
is **no prefix, seed `0xC3CCF6AD`**.

## 6. Decoded vs open

| Item | State | Confidence | Evidence |
|---|---|---|---|
| algorithm + seed | decoded | proven | 804/804 plus seed inversion |
| record layout | decoded | proven | stride formula fits all transitions |
| credit-id space | located | unknown | ids `90278+`, separate from artist records |
| `0xC3CCF6AD` origin | located | unknown | behaves as a compile-time domain-separation salt; no printable preimage found |
| station / mix / cue hashes | located | unknown | may use the same salt or a sibling constant |
| complete `song_id -> title` | partial (99 / 847) | observed | no 1:1 id→title table found in the named tree |

**Smallest decisive next experiment.** Grep the 16 shipped PEs for the literal
`AD F6 CC C3`. If the constant appears next to the one-at-a-time body, the salt
is confirmed as a code constant and the same harness can test whether station and
mix hashes use a sibling seed.

## 8. Open questions

:::open[What is `0xC3CCF6AD`?]
It is a fixed compile-time salt, not the state of a printable namespace string.
`mci_` is the only 4-character prefix that reproduces it and is a coincidence.
The constant may be visible in a shipped binary even though the title EXE is
absent; the 16 package DLLs are the cheapest place to look.
:::

:::open[Do station, mix and cue hashes use the same salt?]
The station hash table resolves under **unseeded** joaat (`radio_wwfm` =
`0xACBC6409`), so at least that table is a different domain. Whether the
`music.dat` set/group keys and the `0x69` node name hashes use
`0xC3CCF6AD` or a sibling constant is untested.
:::

:::open[How do credit ids join to artist records?]
Title records store credit ids in a separate ordinal space starting at 90278,
while artist records are type-`0x07` nodes. The join is positional in the
catalogue but not proven in the format; a resolved pair would settle it.
:::

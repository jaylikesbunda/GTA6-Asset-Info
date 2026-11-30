# `music.dat`

Purpose: the compiled `audio:/config/music.dat` resource - title, artist,
playlist, station and named-tree records - and exactly which of its edges are
proven.

Status: **live**. Titles, artists, the title hash, playlists, station hash
tables and the named tree are decoded. The final `song_id -> title` edge and
artist credits are not. The **station -> airplay playlist** edge is now proven
for Worldwide FM, Radio On-U and The Vault through the `0xb2` music-list sound
record, which is a different structure from the T1/T2 set-group table
([audio identification](10-audio.md)).

## 1. What it is for

`music.dat` is the engine's music catalogue. It holds:

* a title table (804 records) with a seeded joaat key per title;
* an artist table (863 records);
* type-`0x13` playlist tables of `(start_ms, song_id)` pairs;
* two station-hash tables that map `radio_<slug>` / `<slug>` to a music-set
  group id;
* a named object tree (`SONGS`, `FULL_TRACKS`, `INDIVIDUAL_TRACKS`, `STEMS`, …)
  with song-id lists and named sets.

The file is a compiled RAGE "parsable" data file: a tree of type-tagged records
padded with `0xAAAAAAAA`, not a flat table set.

## 2. Corpus

Source: `audio.rpf` offset `0x74E000`, decompressed member, **11,030,779 B**. Stored as 169
zlib parts across `0x74E000`-`0xAAA3E9`.

| quantity | value | scope |
|---|---:|---|
| decompressed size | 11,030,779 B | member |
| root entry count | 86 | file header |
| title records (type `0x0C`) | **804** | full block |
| title table span | `0x5CBB6C` … `0x5E1870` (last record start) | 804 records |
| contiguous radio sub-table | 645 records | `0x5D0018`-`0x5E1870` |
| artist records (type `0x07`) | **863** | `0x5B7460`-`0x5CAE5C` |
| artist record stride | 92 B | observed |
| `0x69` named nodes | 3,888 | full file |
| `0x0F` named sets | 2,704 | full file |
| `0x8F05` / `0x8F` song-id lists | 752 | full file |
| observed song ids | **847** | `song_id_titles_full.tsv` |
| resolved `song_id -> title` | 99 (98 distinct titles) | single-song AWC bridge |
| multi-song playlist records | 5 (4 distinct offsets) | `0x5F6620`, `0x5F71F8`, `0x5F82F4`, `0x5FA12C` + duplicate `0x5F8ADC` |
| station hash table T1 / T2 | 22 / 14 entries | 21 T1 hashes + 2 T2 hashes resolve; 22 distinct banks |
| banks with a proven set group | 22 / 78 | `music.dat` hash tables |

**Count contradiction, flagged.** This page's brief quotes "785 titles, 789
artists". No available artifact reproduces those numbers: the shipped
table has **804** type-`0x0C` title records (804 distinct titles, zero
duplicates) and **863** type-`0x07` artist records (863 distinct names). The
older catalogue `music_tracks.tsv` has 802 because it dropped the one-character
titles `X` and `I`. `847` is reproducible (`song_id_titles_full.tsv`, one row per
observed id). Until a source for 785/789 is produced, treat 804/863 as the byte
counts and 802/863 as the catalogue counts.

## 3. Byte layout

All integers little-endian.

```layout
title: music.dat file header
size: 0x0C before the root table
fields:
  - {at: 0x00, size: 4, type: u32le, name: root_count, value: 86, level: proven, note: "0x56"}
  - {at: 0x04, size: 4, type: u32le, name: size_field, value: 0x006D0EF3, level: unknown, note: "7,147,251; does not equal the 11,030,779-byte file, so it is not a total size"}
  - {at: 0x08, size: 4, type: u32le, name: magic, value: 0x045A88EA, level: proven, note: "compiled RAGE parsable-data magic; bytes EA 88 5A 04"}
  - {at: 0x0C, size: "rest", type: "node[]", name: tree, level: observed, note: "root table then type-tagged records; 0xAAAAAAAA is the null-name/pointer sentinel"}
```

### 3.1 Title record (`0x0C`)

```layout
title: music.dat title record
size: 0x64 + 8 * credit_count
fields:
  - {at: 0x00, size: 4, type: u32le, name: tag, value: 0xAAAAAA0C, level: proven}
  - {at: 0x04, size: 4, type: u32le, name: f4, value: 0x000000AA, level: observed}
  - {at: 0x08, size: 4, type: u32le, name: hash32, level: proven, note: "seeded joaat; see hash32-joaat.md"}
  - {at: 0x0C, size: 64, type: "char[64]", name: title, level: proven, note: "NUL-padded ASCII, 1-61 bytes"}
  - {at: 0x4C, size: 4, type: u32le, name: f76, value: 0, level: observed}
  - {at: 0x50, size: 8, type: u64le, name: f80, value: 0xFFFFFFFFFFFFFFFF, level: observed}
  - {at: 0x58, size: 8, type: u64le, name: f88, value: 0xFFFFFFFFFFFFFFFF, level: observed}
  - {at: 0x60, size: 4, type: u32le, name: credit_count, level: proven, note: "1..6"}
  - {at: 0x64, size: "8 * credit_count", type: "{u32 credit_id, u32 0}[]", name: credits, level: proven, note: "credit ids 0x160A6.., ordinal space from 90278; not joined to artist records"}
```

### 3.2 Artist record (`0x07`)

```layout
title: music.dat artist record
size: 0x5C (92)
fields:
  - {at: 0x00, size: 4, type: u32le, name: id, level: observed, note: "record id; not the credit-id space used by titles"}
  - {at: 0x04, size: 1, type: u8, name: tag, value: 0x07, level: proven, note: "followed by 0xAA 0xAA 0xAA 0xAA"}
  - {at: 0x05, size: 4, type: "u8[4]", name: sentinel, value: 0xAAAAAAAA, level: observed}
  - {at: 0x09, size: 64, type: "char[64]", name: name, level: proven, note: "NUL-padded ASCII"}
  - {at: 0x49, size: 8, type: tag, name: ref_node, level: unknown, note: "02 AA AA AA AA plus 3 bytes; the reference tail is not decoded"}
  - {at: 0x51, size: 11, type: bytes, name: tail, level: unknown}
```

Artist names are grouped in the same order as the title table (African, country,
Latin, Dirty South, …), but the grouping is content evidence, not a stored key.

### 3.3 Playlist table (`0x13`)

```layout
title: music.dat playlist table
size: 8 + 8 * count
fields:
  - {at: 0x00, size: 4, type: u32le, name: tag, value: 0xAAAAAA13, level: proven}
  - {at: 0x04, size: 4, type: u32le, name: count, level: proven}
  - {at: 0x08, size: "8 * count", type: "{u32 start_ms, u32 song_id}[]", name: entries, level: proven, note: "ordered; start_ms matches AWC sample_offset / 48"}
```

A permissive scan finds 1,582 candidate tables; 893 have every id in the observed
`1000..9100` range and monotonic times. Only **five** are multi-song, and they
match the five multi-track AWCs. The other 888 genuine tables are single-song
sets. The 25-entry table at `0x5F6620` matches AWC `0x213135000` **25/25** in
both ids and start times; `0x5F8ADC` is byte-identical to it.

### 3.4 Station hash table (`0x04`)

```layout
title: music.dat station table
size: 8 + 8 * count
fields:
  - {at: 0x00, size: 4, type: u32le, name: tag, value: 0xAAAAAA04, level: proven}
  - {at: 0x04, size: 4, type: u32le, name: zero, value: 0, level: observed}
  - {at: 0x08, size: "8 * count", type: "{u32 hash, u32 set_group}[]", name: entries, level: observed, note: "T1 at 0x112020, 22 entries, hash of radio_<slug>; T2 at 0x124684, 14 entries, hash of <slug> or a style word"}
```

Resolved examples: `radio_wwfm` `0xACBC6409` → `0x2647`; `radio_mudclub`
`0xFD094486` → `0x2658`; `radio_kaleidoscope_fm` `0xEF31C3E4` → `0x2646`;
`radio_leonida_jazz_radio` `0x0D1D1DEF` → `0x2648`. T2 resolves `wwfm` → `0x2647`
and `gang_kolt` → `0x264B`; five T2 hashes are genre/style words
(`Pop`, `Rock`, `Metal`, `Punk`, `OFF`), not station slugs.

### 3.5 Named tree records

```layout
title: 0x69 named node
size: 0x4C
fields:
  - {at: 0x00, size: 5, type: bytes, name: tag, value: "69 AA AA AA AA", level: proven}
  - {at: 0x05, size: 67, type: "char[67]", name: name_pad, level: proven, note: "64-byte NUL-padded name + 3 pad bytes; names like SONGS, FULL_TRACKS, INDIVIDUAL_TRACKS, STEMS"}
  - {at: 0x48, size: 4, type: u32le, name: pointer, level: proven, note: "byte offset; pointer & ~7 is an 8-byte-aligned block, the low 3 bits select a field. Not a unique record pointer: 951 of 1,175 distinct values are shared by multiple names"}
```

```layout
title: 0x8F05 song-id list
size: 8 + 4 + 4 * count
fields:
  - {at: 0x00, size: 8, type: bytes, name: tag, value: "8F 05 AA AA AA 00 00 00", level: proven, note: "also bare 8F AA AA AA AA 00 00 00"}
  - {at: 0x08, size: 4, type: u32le, name: count, level: proven}
  - {at: 0x0C, size: "4 * count", type: "u32le[]", name: song_ids, level: proven}
```

```layout
title: 0x0F named set
size: 0x14
fields:
  - {at: 0x00, size: 8, type: bytes, name: tag, value: "0F AA AA AA AA 00 00 00", level: proven}
  - {at: 0x08, size: 4, type: u32le, name: name_hash, level: unknown, note: "does not resolve against 3.85 M extracted strings (2/2,704, both dialogue); hashed asset names, not text"}
  - {at: 0x0C, size: 4, type: u32le, name: a, level: unknown, note: "usually 0xFFFFFFFF; small sequential values in the cluster after the title table"}
  - {at: 0x10, size: 4, type: u32le, name: b, level: unknown}
```

The named tree is **not** the idle→title map. Nodes sharing `pointer & ~7` point
at adjacent flag bytes in a category/presence array (e.g. `BASS`, `DRUMS`,
`INST` all select `0x10A52`). The pointer is a slot in that array, not a title
record pointer. The `0x63`/`0x62` records at those addresses are parameter
records (durations/fades), consistent with `SONGS_W_TRANSITIONS`.

## 4. Decoded vs open

| Edge | State | Confidence | Evidence |
|---|---|---|---|
| title text + `hash32` | decoded | proven | 804/804; seeded joaat |
| artist names | decoded | proven | 863 records |
| playlist tables | decoded | proven | 25/25 id and time match to an AWC; 41/41 for Worldwide FM; 24/24 On-U; 22/22 Haitian |
| station hash → set group | decoded | proven | 21/22 T1 + 1/14 T2 resolve by joaat |
| AWC → title | decoded for 99 titles | observed | `stream_id == joaat(title)`; 101 AWCs |
| `song_id -> title` (all 847) | **partial: 99** | unknown | final edge behind a flag/category array |
| set group → playlist | **not linked** | unknown | group ids occur in tables and a packed array near `0x906000`, but no structure holds the playlist offsets |
| station → **airplay** mix/playlist | **3 premixed stations proven** | proven | `0xb2` music-list sound record: wave id == AWC marker-stream id (unique among 1,169,174), duration exact, 1-bit control 0/9 |
| station → bank/AWC (rotation pools) | 78-bank names, 1 confirmed mix + 2 VCRR mixes by audio | observed | RPF9 TOC encrypted; audio pool consistency is the usable edge |
| artist credits | **not joined** | unknown | title credit ids (`90278+`) separate from artist records |
| inferred title blocks | content guesses | inferred | 645-track / 19-block groupings; superseded where proven |

Worldwide FM is the full chain: AWC `0x264D72000` → playlist `0x5FA12C`
(41/41) → `joaat("radio_wwfm")` `0xACBC6409` → set group `0x2647` → GXT/UI
*Worldwide FM*. The reverse edge from group `0x2647` to playlist `0x5FA12C` is
still missing.

**The airplay edge is separate from the set group.** Each music station has a
`0xb2` category list. For three stations that list holds exactly one slot,
pointing at the premixed AWC; the slot's 29-bit wave id equals the AWC's
marker-stream id and its declared duration matches. The three chains are:

* Worldwide FM: `0x2647` → wave `0x1DE01D90` → `0x264D72000` → `0x5FA12C` 41/41;
* Radio On-U: `0x266B` → wave `0x1C715303` → `0x1E81B1000` → `0x5F82F4` 24/24;
* The Vault Radio: `0x27CC` → wave `0x09B3F224` → `0x213135000` → `0x5F6620` 25/25
  (duplicate `0x5F8ADC`).

No station object references the playlist hashes at `0x6CC1A7`, so this sound
record is the only station-side join. Details and controls:
[`research/audio-identification.md`](10-audio.md).

**Smallest decisive next experiment.** Recover the flag array addressed by the
`0x69` pointer. For each contiguous offset list, record the byte at each offset
and the names that share it. Determine whether the array is indexed by song id
(length ~9,100, ids 1000-9100) or by stem category (8-64 entries). If a song-id
array exists, intersect its set bits with the 99 known ids: two independent
anchors would calibrate the id→title edge and let the remaining 748 ids resolve.

## 6. Open questions

:::open[What table joins a `song_id` to a title?]
99 of 847 ids are bridged through single-song AWCs whose stream id is
`joaat(title)`. The named tree, song-id lists and named sets are decoded, but the
final edge is a flag/category array addressed by the `0x69` pointer. The owner of
that array (per song, per stem, or per asset slot) is the exact remaining
unknown.
:::

:::open[What joins a station's music-set group to its playlist?]
The **airplay** join is now proven for four stations (three premixed plus The
Vault's metadata chain) through the `0xb2` music-list sound record (wave id ==
AWC marker-stream id), not through a group table, and audio-proven for two VCRR
mixes. The group id itself still has no decoded edge to a playlist offset:
`0x2647` and `0x5FA12C` are known independently but not joined. Whether the group
is a scheduler pool, a mix category or a legacy tag is open.
Experiment: recover the `0x36` group-list records' semantics, or read the
playlist-key writer in the EXE.
:::

:::open[How do title credit ids map to artist records?]
Title records store credit ids in the `90278+` space; artist records are
type-`0x07` nodes with their own ids. The positional catalogue association is
used for display but is not a decoded edge.
:::

:::open[Do the 785/789 counts quoted in the brief exist in another copy?]
No available artifact supports them. They may come from a newer dedup pass
or a different region of the file. Until a source path is produced, the
reproducible counts are 804 title records and 863 artist records.
:::

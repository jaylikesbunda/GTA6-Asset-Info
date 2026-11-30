# `gta6.db`

Purpose: the 417 MiB SQLite metadata database built from the extracted tree -
what it indexes, how it is laid out, and what each count actually covers.

Status: **live**. Database builds deterministically from the extract tree; the
`schema` is stable. Several derived columns are stale and are corrected in the
wiki (see §5).

## 1. What it is for

`gta6.db` is the project's name oracle. It turns 16,528 carved files into a
searchable string corpus, resolves recovered names to `joaat` and CRC-32, and
joins station / track / artist / entity ids to their source file and byte offset.
Every other resolver in this repo - GXT joins, PSIN hash resolution, radio
labelling - consumes it as a dictionary.

It is a **derived artefact**, not a game format. Rebuilding it does not touch the
package.

## 2. Corpus

Source: the repository extract tree, read-only, plus package config files. The build
date recorded in the report is `2026-11-20T08:03:53Z`.

| quantity | value |
|---|---:|
| database size | 417.4 MiB |
| files indexed | **16,528** (1.8 GiB) |
| duplicate SHA-1 files | 202 |
| strings extracted | **3,846,698** |
| name/hash rows | **182,341** |
| radio station banks | 78 (24 with a verified display name) |
| track titles | 802 catalogued (804 records in the format) |
| artist names | 863 |
| GXT string blobs | 12 |

Files by source:

| source | files | bytes |
|---|---:|---:|
| `data.rpf` | 14,208 | 948.7 MiB |
| `audio.rpf@0x30695C000` | 5 | 255.9 MiB |
| `audio.rpf@0x10136B000` | 686 | 254.6 MiB |
| `audio.rpf@0xF2E7000` | 31 | 228.4 MiB |
| `audio.rpf` | 246 | 96.2 MiB |
| `common.rpf` | 331 | 48.3 MiB |
| `script.rpf` | 1,014 | 6.2 MiB |
| package | 6 | 824.3 KiB |
| `appdata0.rpf` | 1 | 7.8 KiB |

Extensions:

| ext | files | bytes |
|---|---:|---:|
| rsc | 8,800 | 770.4 MiB |
| bin | 4,078 | 207.6 MiB |
| pso | 2,444 | 90.5 MiB |
| awc | 943 | 729.2 MiB |
| xml | 257 | 40.6 MiB |

String origins:

| origin | strings |
|---|---:|
| ascii (printable-run scan) | 3,481,996 |
| gxt (NUL-separated blocks) | 360,698 |
| utf16 | 4,004 |

Name rows by kind (sums exactly to 182,341):

| kind | rows |
|---|---:|
| gxt | 176,249 |
| game_path | 3,419 |
| artist | 863 |
| track | 802 |
| vehicle | 269 |
| animal | 255 |
| package_file | 104 |
| challenge | 80 |
| station_bank | 78 |
| station_slug | 78 |
| weapon | 68 |
| mission | 39 |
| station_display | 24 |
| character_code | 8 |
| chapter | 5 |

## 3. Byte layout

### 3.1 File header

`gta6.db` is a standard SQLite 3 database. The 100-byte header is fully
specified by SQLite; the values below are what this build writes.

```layout
title: SQLite 3 database header
size: 0x64
fields:
  - {at: 0x00, size: 16, type: "char[16]", name: magic, value: "SQLite format 3\0", level: sourced, note: "SQLite file-format spec"}
  - {at: 0x10, size: 2, type: u16be, name: page_size, level: sourced, note: "4096 by default in this build"}
  - {at: 0x12, size: 1, type: u8, name: write_version, level: sourced, note: "1 = legacy rollback journal; 2 = WAL"}
  - {at: 0x13, size: 1, type: u8, name: read_version, level: sourced}
  - {at: 0x14, size: 1, type: u8, name: reserved_per_page, level: sourced, note: "0"}
  - {at: 0x15, size: 1, type: u8, name: max_payload_fraction, value: 64, level: sourced}
  - {at: 0x16, size: 1, type: u8, name: min_payload_fraction, value: 32, level: sourced}
  - {at: 0x17, size: 1, type: u8, name: leaf_payload_fraction, value: 32, level: sourced}
  - {at: 0x18, size: 4, type: u32be, name: file_change_counter, level: sourced}
  - {at: 0x1C, size: 4, type: u32be, name: database_pages, level: sourced, note: "page count × page size ≈ 417.4 MiB"}
  - {at: 0x20, size: 4, type: u32be, name: freelist_trunk, level: sourced}
  - {at: 0x24, size: 4, type: u32be, name: freelist_pages, level: sourced}
  - {at: 0x28, size: 4, type: u32be, name: schema_cookie, level: sourced}
  - {at: 0x2C, size: 4, type: u32be, name: schema_format, level: sourced, note: "1..4; 4 for modern files"}
  - {at: 0x30, size: 4, type: u32be, name: default_cache_size, level: sourced}
  - {at: 0x34, size: 4, type: u32be, name: largest_root_page, level: sourced, note: "0 unless auto-vacuum"}
  - {at: 0x38, size: 4, type: u32be, name: text_encoding, level: sourced, note: "1 = UTF-8"}
  - {at: 0x3C, size: 4, type: u32be, name: user_version, level: sourced}
  - {at: 0x40, size: 4, type: u32be, name: incremental_vacuum, level: sourced}
  - {at: 0x44, size: 4, type: u32be, name: application_id, level: sourced}
  - {at: 0x48, size: 20, type: "u8[20]", name: reserved, level: sourced, note: "must be zero"}
  - {at: 0x5C, size: 4, type: u32be, name: version_valid_for, level: sourced}
  - {at: 0x60, size: 4, type: u32be, name: sqlite_version, level: sourced}
```

### 3.2 Logical schema

Rows are SQLite records: a varint header length, one serial-type varint per
column, then the values. Offsets are therefore record-relative, not file
offsets; every row carries an explicit source location in the columns below.

```layout
title: files row
size: variable (SQLite record)
fields:
  - {at: "+0", size: 1, type: varint, name: header_length, level: sourced}
  - {at: "varies", size: 1, type: varint, name: id, level: proven}
  - {at: "varies", size: 1, type: varint, name: source, level: proven, note: "data.rpf, audio.rpf, common.rpf, script.rpf, package, appdata0.rpf"}
  - {at: "varies", size: "text", name: relpath, level: proven, note: "carve locator h<archive>/<offset>.<ext>, not a game path"}
  - {at: "varies", size: "text", name: archive, level: proven}
  - {at: "varies", size: "varint", name: archive_offset, level: proven}
  - {at: "varies", size: "varint", name: file_offset, level: proven}
  - {at: "varies", size: "varint", name: size, level: proven}
  - {at: "varies", size: "text", name: ext, level: proven}
  - {at: "varies", size: "text", name: sha1, level: proven, note: "of the carved bytes"}
  - {at: "varies", size: "text", name: kind, level: observed}
  - {at: "varies", size: "text", name: note, level: observed}
```

Tables:

| table | columns | purpose |
|---|---|---|
| `files` | id, source, relpath, archive, archive_offset, file_offset, size, ext, sha1, kind, note | one row per carved file |
| `strings` | id, file_id, offset, text, encoding, origin | printable runs and GXT text; FTS5 index `strings_fts` |
| `names` | id, name, kind, joaat, crc32, file_id, offset, confidence, note | resolved names and hashes |
| `stations` | id, idx, bank_name, slug, display_name, file_id, offset, source, confidence, note | 78 banks |
| `tracks` | id, idx, title, hash32, file_id, offset, station_id, station_confidence | 802 catalogued titles |
| `artists` | id, idx, name, file_id, offset | 863 artist names |
| `entities` | id, kind, name, model_id, display_name, file_id, offset, evidence, confidence | vehicles, animals, weapons, missions, cards |
| `blobs` | id, file_id, format, offset, length, string_count, note | 12 detected GXT blocks |
| `audio_entries`, `package_manifest`, `meta` | - | raw TSV rows and build metadata |

Every `strings` and `entities` row carries `file_id` + `offset`, so a hit is
recoverable with `python -m gta6db file <id|substring>`.

## 4. What it is good for

* **Name/hash lookup:** `python -m gta6db hash 0x3fe5136d` and
  `hash flash_fm --text`.
* **Full-text search:** `search "Flash FM"`, `search "Candy Suxxx" --ext rsc`.
* **Station / track views:** `station emotion --tracks`, `track NIGHT`.
* **Entity exports:** `export vehicles vehicles.csv` (269 model ids), `export
  animals`, `export weapons` (68), `export missions` (39), `export challenges`
  (80).
* **Dictionary for PSIN and GXT:** `joaat` coverage is what resolved `item`,
  `position`, `heading`, `flags` and 126 of 19,518 PSIN value hashes.

The database is a **SQLite file**; there is no custom codec or obfuscation. The
build is deterministic given the same extract tree, though SQLite page layout may
differ.

## 5. Stale columns and corrections

These are the places where `gta6.db` still carries an older model. The wiki
values supersede them; do not re-derive from the column.

| Column / section | Stored model | Current model | Where corrected |
|---|---|---|---|
| `tracks.hash32` note | "not joaat or CRC32" | it is **seeded** joaat (`0xC3CCF6AD`); the test used seed 0 | [`hash32-joaat.md`](16-hashes.md) |
| `tracks` count | 802 | 804 type-`0x0C` records; `X` and `I` were filtered by `len >= 2` | [`music-dat.md`](18-music.md) |
| GXT keys | "string data but no key table" | key table present and indexed; 54,118 distinct keys | [`gxt-localization.md`](15-localization.md) |
| `station -> block` inference | 19 contiguous title blocks by genre | only 5 multi-song playlists are real; block edges are content guesses | [`music-dat.md`](18-music.md) |
| ped model names | not recovered | still not recovered; animal species and card codes only | - |
| audio decode | "AWC contents untouched" | codec census and decode now complete elsewhere | [`awc-adat-opus.md`](10-audio.md) |

The station→block table in `metadata-db.md` §3 is the most misleading derived
artefact: the Worldwide FM AWC proves at least part of the "world/eclectic"
block is Worldwide FM, not Kaleidoscope/Stockyard.

## 6. Decoded vs open

| Item | State | Confidence | Evidence |
|---|---|---|---|
| file/string/name counts | decoded | proven | reproducible `stats` |
| schema and offsets | decoded | proven | every row has a source location |
| hash columns (`joaat`, `crc32`) | decoded | proven | recomputed in the build |
| GXT block boundaries | decoded | observed | 12 content-detected blobs |
| GXT key attribution **inside `gta6.db`** | absent | - | use `gxt-key-index.sqlite` instead |
| track→station blocks | inferred | unknown | content, not a keyed table |
| ped model table | absent | unknown | lives in `data/ttdb/peds/*.ttpf`, not indexed |
| mission list | partial | observed | 39 ids from the progress menu only |
| RPF9 real paths | absent | awaiting EXE | TOC encrypted |

**Smallest decisive next experiment.** Rebuild `names` with the 54,118 GXT keys
and the 692,457 PSIN candidate tokens added as first-class rows, then re-run
`psin xrefs` and the GXT typed joins against the larger dictionary. The current
`names` table stops at 182,341 rows, which is why PSIN value coverage is 0.65 %
and why several schema field hashes stay anonymous. No game bytes are needed:
both dictionaries already exist as local artefacts.

## 8. Open questions

:::open[Why does `gta6.db` not include the GXT key table?]
The build predates the key index and parses only NUL-separated string blocks. The
keys are now indexed; a rebuild that imports
them would turn 176,249 unkeyed `gxt` name rows into keyed labels.
:::

:::open[Where are the ped model names?]
The dump exposes animal species and character-card codes, but no `mp_m_*` /
`a_m_*` ped table in the carved `data.rpf` members. The ped metadata lives in
`data/ttdb/peds/*.ttpf`, which was not indexed. A TTDB text pass is the direct
experiment.
:::

:::open[How much name yield is left in the unscanned archives?]
`levels.rpf` (76 GB), `textures.rpf`, `navmeshes.rpf`, `movies.rpf`, `packs.rpf`,
`anim.rpf` and `shaders.rpf` were not scanned. `packs.rpf` alone is known to hold
471 PSIN documents and 4,478 `0DRP` resources in its first 1 GiB. A bounded
string-only pass over its first 1 GiB would estimate the yield cheaply.
:::

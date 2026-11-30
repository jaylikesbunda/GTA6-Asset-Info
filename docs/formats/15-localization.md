# GXT localization

Purpose: the GXT string resources in `data.rpf` - how 54,118 keys hash into
0x110-byte buckets, how a key resolves to text, and how locale variants are
stored.

Status: **live**. Key index, direct locators and variant locators are decoded
and verified across six languages. The rule that selects a variant is unknown.

## 1. What it is for

Every localised UI string, station name, mission title, vehicle label and hint
lives in a GXT resource. The engine hashes a key spelling (lowercase, unseeded
`joaat`), looks it up in a bucket table, and follows a locator into a text page.
Locale copies keep the **same key order** and the same bucket geometry while
their text offsets move, which is what makes the structure verifiable: six
independent copies constrain the same index.

## 2. Corpus

Twelve resources, two banks per language, six languages. Paths are archive carves.

| language | large bank | small bank |
|---|---|---|
| en | `h11de000/019be010.rsc` | `h11de000/01b89010.rsc` |
| pt | `h1c2e000/02458010.rsc` | `h1c2e000/02637010.rsc` |
| fr | `h26e3000/044b3010.rsc` | `h26e3000/046a2010.rsc` |
| de | `h4751000/04f8f010.rsc` | `h4751000/05180010.rsc` |
| it | `h5230000/05a1a010.rsc` | `h5230000/05c00010.rsc` |
| es | `h9326000/09b7e010.rsc` | `h9326000/09d66010.rsc` |

| quantity | value | scope |
|---|---:|---|
| resources | 12 | 6 languages × 2 banks |
| distinct keys | **54,118** | 36,888 large + 17,230 small; shared between banks = 0 |
| key rows indexed | 324,708 | 54,118 × 6 |
| direct text locations | **323,383** | all rows except variant rows |
| variant groups | **1,325** | all languages |
| variant text locations | **3,643** | all languages |
| empty direct rows | 11 per language (large bank) | keys whose text is the empty string |
| buckets, large / small | 4,096 / 2,048 | both powers of two |

Variant rows by language: de 180 groups / 438 rows, es 177 / 384, fr 254 / 456,
it 655 / 2,209, pt 59 / 156. English has no variant rows. **[proven]**

Bucket probe distances, large bank: 36,819 keys at distance 0, 66 at distance 1,
3 at distance 2 (69 displaced). Small bank: 17,201 at 0, 29 at 1. Every displaced
key is reachable by stepping over full buckets. **[proven]**

## 3. Byte layout

All integers little-endian. Pointers are offsets from a `0x50000000` system
base.

```layout
title: GXT RSC resource header
size: 0x18 before the descriptor chain
fields:
  - {at: 0x00, size: 8, type: u64le, name: zero, value: 0, level: observed}
  - {at: 0x08, size: 8, type: u64le, name: root_pointer, level: proven, note: "0x50000000-based; root = value - 0x50000000, 0x100 <= root < file size"}
  - {at: 0x10, size: 8, type: "char[8]", name: resource_magic, value: "0DRP\x7a\0\0\0", level: proven, note: "0DRP resource version 0x7A"}
```

```layout
title: GXT descriptor (chained backwards from root)
size: 0x10
fields:
  - {at: 0x00, size: 4, type: u32le, name: tag, level: proven, note: "0x101 key table, 0xA8478889 locator table, 0x956A9DF5 variant-group table, 0x10075946 variant-item table, 0x10 text page"}
  - {at: 0x04, size: 4, type: u32le, name: length, level: proven}
  - {at: 0x08, size: 8, type: u64le, name: pointer, level: proven, note: "0x50000000-based byte offset"}
```

Descriptors are read from `root-0x10` downwards in 16-byte steps until the
`0xA8478889` locator table is seen, then reversed. The `0x101` descriptor points
at the bucket array; `0x10` descriptors are text pages in page-id order.

### 3.1 Bucket and key row

```layout
title: GXT bucket
size: 0x110
fields:
  - {at: 0x00, size: 16, type: "u8[16]", name: fingerprints, level: proven, note: "one byte per slot; low seven bits of the slot's key, 0x80 = empty"}
  - {at: 0x10, size: "16 * 16", type: "key_row[]", name: rows, level: proven, note: "16 rows, one per slot"}
```

A bucket is 272 bytes: 16 fingerprint bytes followed by 16 key rows. The
initial bucket is `(key >> 7) & (bucket_count - 1)`. Probing is linear over
buckets: a lookup may only stop at an empty fingerprint, so a full bucket (all
16 fingerprint bytes < 0x80) forces a step to the next bucket.

```layout
title: GXT key row
size: 0x10
fields:
  - {at: 0x00, size: 4, type: u32le, name: key, level: proven, note: "unseeded joaat of the ASCII-lowercased identifier, e.g. radio_wwfm = 0xACBC6409"}
  - {at: 0x04, size: 4, type: u32le, name: pad, value: 0, level: observed}
  - {at: 0x08, size: 8, type: u64le, name: value, level: proven, note: "bits 0..23 = flag (1 direct, 7 variant); bits 24..63 = slot index"}
```

The record's fingerprint byte equals `key & 0x7F`; empty slots are `0x80`.

### 3.2 Direct locator

```layout
title: GXT locator row (direct, flag 1)
size: 0x10
fields:
  - {at: 0x00, size: 4, type: u32le, name: zero_a, value: 0, level: observed}
  - {at: 0x04, size: 4, type: u32le, name: zero_b, value: 0, level: observed}
  - {at: 0x08, size: 8, type: u64le, name: locator, level: proven, note: "low 20 bits = text page id starting at 4; high 44 bits = byte offset within that page"}
```

Resolution: `page_index = (locator & 0xFFFFF) - 4`; `within = locator >> 20`;
text starts at `text_page[page_index].offset + within`, must start at a NUL
boundary, and is NUL-terminated UTF-8. Every direct locator in the corpus landed
on a bounded UTF-8 string. **[proven]**

Direct slots are dense: the sorted slot list equals `0 .. offset_size/16 - 1`.

### 3.3 Variant group and item

```layout
title: GXT variant group (flag 7)
size: 0x20
fields:
  - {at: 0x00, size: 8, type: u64le, name: pad, value: 0, level: observed}
  - {at: 0x08, size: 4, type: u32le, name: count, level: proven, note: "number of forms for this key"}
  - {at: 0x0C, size: 4, type: u32le, name: capacity, level: proven, note: "equal to count in every group"}
  - {at: 0x10, size: 8, type: u64le, name: item_ref, level: proven, note: "low 24 bits = 8 (type tag); high 40 bits = first item slot; slots are even and consecutive"}
  - {at: 0x18, size: 8, type: u64le, name: group_attributes, level: unknown, note: "attribute bits shared by the group; selection role unresolved"}
```

```layout
title: GXT variant item
size: 0x20
fields:
  - {at: 0x00, size: 8, type: u64le, name: locator, level: proven, note: "same encoding as a direct locator"}
  - {at: 0x08, size: 8, type: u64le, name: attributes, level: unknown, note: "per-form attribute word; 11-16 distinct values per language"}
  - {at: 0x10, size: 16, type: "u8[16]", name: zero_tail, value: 0, level: observed}
```

Variant group slots and item slots are each dense (every even slot is used), so
the tables account for all 1,325 groups and 3,643 records with no holes.

### 3.4 Text page

A page is a raw byte region described by a `0x10` descriptor. Text is
NUL-separated UTF-8. The low 20 bits of a locator encode `page_index + 4`: the
first text page is index 0 and is encoded as 4. Encoded ids 0-3 are therefore
never valid locators.

Large-bank pages are 1 MiB + 1 MiB + remainder; the English small bank has one
~0.99 MiB page, and the non-English small banks add a remainder page.

## 4. Decoded vs open

| Item | State | Confidence | Evidence |
|---|---|---|---|
| descriptor chain / root pointer | decoded | proven | 12/12 resources parse |
| bucket geometry 0x110 | decoded | proven | `key_size % 0x110 == 0`; 4,096 / 2,048 buckets |
| initial bucket `(key >> 7) & (n-1)` | decoded | proven | every key reachable with the full-bucket stop rule |
| fingerprint byte = `key & 0x7F`, empty 0x80 | decoded | proven | 324,708 rows |
| direct locator split | decoded | proven | 323,383 rows land on UTF-8 boundaries |
| variant group/item tables | decoded | proven | all 1,325 groups / 3,643 records accounted for |
| cross-language key order | decoded | proven | identical key vectors in all six copies |
| variant **selection rule** | **unknown** | unknown | attribute words 11-16 distinct per language |
| encoded page ids 0-3 | located | unknown | locators never select them |
| 11 empty strings per language | located | unknown | same keys, all languages |

Typed joins corroborate the index independently: 97 mission names, 145 mission
descriptions, 543 vehicle label references and 255 ped/animal label references
resolve from explicit label fields, and 20 station labels resolve via explicit
`radio_*` UI keys. A fixed-XOR shift control found **0** matches. **[observed]**

**Smallest decisive next experiment.** Label a small set of obvious alternations
(e.g. a French key with two forms and a direct English value), hold out entire
keys, and test whether an attribute bit or pair predicts the chosen form. Reject
a selector that changes meaning across unrelated keys or performs no better than
"pick the first variant".

## 6. Open questions

:::open[What attribute rule selects a GXT locale variant?]
All 1,325 groups and 3,643 records are indexed, and the group/item attribute
words are read, but their semantics are not known. A held-out alternation test
is the smallest decisive experiment.
:::

:::open[What do the 11 empty strings in the large bank mean?]
Eleven keys per language resolve to an empty NUL string. They may be deleted
strings, platform-only placeholders, or keys whose text lives in another
resource. Checking whether their key spellings cluster in one namespace would
cheaply rule out one of these.
:::

:::open[Why is a locator's page id biased by 4?]
Encoded ids 0-3 are never selected. The bias may reserve slots for non-text
tables, or the id space may simply start at a fixed base. A descriptor dump of a
minimal resource would show which.
:::

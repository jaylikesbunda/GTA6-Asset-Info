# AWC / ADAT audio

Purpose: the `ADAT` audio-wave container used by every sound bank in
`audio.rpf`, the four codecs it actually carries, and the packet framing that a
host decoder has to reproduce.

Status: **live**. Container and codec identification are decoded; the
title-side `CreateSourceVoice` format choice is still EXE-dependent.

## 1. What it is for

An AWC is a bank of one or more audio streams plus a chunk table that describes
them. The engine opens a bank, reads each stream's format chunk, and hands the
packets to the platform audio path. In this build the path is XAudio2 2.9 on
Xbox: PCM can be submitted directly, XMA2 is a console source format, and Opus
is decoded in software before the voice. `Bink2Scarlett.dll` only imports
`XAudio2_9.dll!#1` (`XAudio2Create`); the AWC format choice therefore lives in
the absent title executable. **[awaiting EXE]**

`audio.rpf` is 28,543,454,672 B. Its RPF9 record table is encrypted, so AWCs are
found by scanning for `ADAT` on 4 KiB boundaries and validating the header; all
7,159 hits in this copy parse. **[observed]**

## 2. Corpus

| quantity | value | scope |
|---|---:|---|
| AWC records | 7,159 | whole `audio.rpf`, 4 KiB-aligned scan |
| parse failures | 0 | same |
| stream records | 1,606,240 | inside those AWCs |
| streams with a format chunk | 1,603,122 | same |
| marker/aux streams without a format chunk | 3,118 | same |
| unknown codec ids | 0 | same |
| music AWCs (`0xFF250001`, long-form) | 1,729 | 91.6 h, 5.64 GB payload |
| `0x48` channel entries | 3,116 | 2,560 stereo / 556 mono |

An AWC can mix codecs, so the per-codec file column below sums to 7,162, not
7,159.

| id | codec | AWC files | stream records | data bytes | rates | channels |
|---:|---|---:|---:|---:|---|---|
| 0 | PCM signed 16-bit LE | 3 | 19 | 283,686 | 48,000 (18), 44,100 (1) | mono |
| 1 | ADPCM | **0** | **0** | 0 | - | - |
| 2 | PCM float32 LE | 43 | 227 | 58,417,152 | 48,000 (all) | mono |
| 5 | XMA2 | 151 | 1,818 | 102,309,888 | 32,000 (1,812) + 6 outliers | mono |
| 11 | Opus | 6,965 | 1,601,058 | 22,526,812,160 | 32,000 / 48,000 / 12,000 / 28,000 / 22,050 / 36,000 / 11,025 | mono 1,580,626 / stereo 20,432 |

Opus is 22.53 GB of 22.69 GB of format-bearing payload, **~99.3 %**. XMA2 is
0.45 %, PCM float32 0.26 %, PCM16 0.001 %. **[observed]**

Codec ids were established by decoding, not by name: every PCM16 stream has
`data_bytes / declared_samples == 2.000000`; every float32 stream `== 4.000000`;
XMA2 decodes with FFmpeg 9.1's `xma2` decoder inside a `XMA2WAVEFORMATEX`;
Opus packets begin `0xF8` (mono) or `0xFC` (stereo), 20 ms per packet, and decode
with libopus. **[proven]** for the sampled representatives; **[observed]** for
the 1.6 M remainder, which is assumed consistent with its id.

The six XMA2 rate-field outliers are `32,007 / 32,016 / 32,035 / 32,040`. All
six decode as XMA2; the low bits of the rate word are unresolved.

## 3. Byte layout

All integers little-endian unless marked. `header_length` counts from `+0x00`
and ends exactly where the first chunk body may begin (chunk bodies are chained,
not necessarily contiguous with the header).

```layout
title: AWC / ADAT header
size: header_length (0x40, 0x48, 0x1D90, ... )
fields:
  - {at: 0x00, size: 4, type: "char[4]", name: magic, value: "ADAT", level: proven}
  - {at: 0x04, size: 4, type: u32le, name: flags, level: proven, note: "0xFF250001 and 0xFF210001 dominate; individual bits below are proven by their optional tables"}
  - {at: 0x08, size: 4, type: u32le, name: stream_count, level: proven, note: "2 for Worldwide FM, 174 for a speech bank"}
  - {at: 0x0C, size: 4, type: u32le, name: header_length, level: proven, note: "0x1D90 when 174 streams, 0x48 for a 2-stream music bank"}
  - {at: "0x10", size: "2 * stream_count", type: "u16le[]", name: first_chunk, level: proven, note: "only if flags & 0x00010000; per-stream index into the chunk table; Worldwide FM = [0, 3]"}
  - {at: "0x10 + (2*stream_count if flag else 0)", size: "4 * (stream_count + 1)", type: "u32le[]", name: extra_table, level: unknown, note: "only if flags & 0x00200000; three words for Worldwide FM (0x0449A8E7, 0, 0x92CFAE9E); role not established"}
  - {at: "after optional tables", size: "4 * stream_count", type: "u32le[]", name: stream_table, level: proven, note: "chunk_count = word >> 29; stream_id = word & 0x1FFFFFFF"}
  - {at: "after stream_table", size: "8 * total_chunks", type: "chunk_entry[]", name: chunks, level: proven}
```

`total_chunks = sum(stream_table[i] >> 29)`. For `0x264D72000` the words are
`0x60000000` (3 chunks) and `0x3DE01D90` (1 chunk), stream ids 0 and
`0x1DE01D90`.

```layout
title: AWC chunk-table entry (8 bytes)
size: 0x08
fields:
  - {at: 0x00, size: "28 bits", type: u64le.bitfield, name: offset, level: proven, note: "byte offset from the start of the AWC"}
  - {at: "bits 28..55", size: "28 bits", type: u64le.bitfield, name: size, level: proven, note: "body size in bytes"}
  - {at: "bits 56..63", size: 1, type: u8, name: type, level: proven, note: "0x48, 0x55, 0xA3, 0xBD in music banks; also 0x36, 0x5A, 0x68, 0x76, 0xD9 elsewhere"}
```

Measured on `0x264D72000`: type `0x48` size `0x1C` @ `0x400`; `0x55` size
`0x76A2000` @ `0x6D0`; `0xA3` size `0x3B8` @ `0x48`; `0xBD` size `0x2B0` @
`0x41C`. The chunk table is not sorted by offset or type; `first_chunk` is the
only ordering hint. **[proven]** for this bank, **[observed]** generally.

### 3.1 `0x76` / `0xFA` format chunk (32 bytes)

Used by speech, SFX and streamed banks. This is the chunk that carries the codec
id for most of the corpus.

```layout
title: 0x76 stream-format chunk
size: 0x20
fields:
  - {at: 0x00, size: 4, type: u32le, name: declared_samples, level: proven, note: "6377 for the PCM16 representative; 40960 for the float32 one; 58880 declared / 58112 decoded for XMA2"}
  - {at: 0x04, size: 4, type: u32le, name: reserved_ff, value: 0xFFFFFFFF, level: observed}
  - {at: 0x08, size: 2, type: u16le, name: sample_rate, level: proven, note: "0xBB80 = 48,000; 0x7D00 = 32,000"}
  - {at: 0x0A, size: 2, type: u16le, name: unknown_0a, level: unknown, note: "varies per stream (0x008B, 0x0196, 0x0050); behaves like a gain or priority word"}
  - {at: 0x0C, size: 4, type: u32le, name: unknown_0c, level: unknown, note: "repeats declared_samples on the PCM16 and Opus-mono representatives, differs on PCM float32 (420 vs 40,960) and XMA2 (58,031 vs 58,880); not a sample count"}
  - {at: 0x10, size: 4, type: u32le, name: zero_10, value: 0, level: observed}
  - {at: 0x14, size: 2, type: u16le, name: unknown_14, level: unknown, note: "0 on the PCM16 and Opus representatives, 0x01C6 on XMA2; codec-conditional"}
  - {at: 0x16, size: 4, type: u32le, name: unknown_16, level: unknown, note: "0xFFFFFFFF on PCM16/Opus, 0 on XMA2; bytes 0x16..0x19"}
  - {at: 0x1A, size: 2, type: u16le, name: unknown_1a, level: unknown, note: "0x43B9, 0x58CB, 0x1DCB, 0x4134 in the representatives; looks like a format/stream signature"}
  - {at: 0x1C, size: 1, type: u8, name: codec, level: proven, note: "0, 2, 5, 11; no stream carries 1"}
  - {at: 0x1D, size: 1, type: u8, name: channels, level: proven, note: "1 = mono, 2 = stereo; no higher value observed"}
  - {at: 0x1E, size: 2, type: u16le, name: zero_1e, value: 0, level: observed}
```

### 3.2 `0x48` stream-format chunk (music / long-form)

```layout
title: 0x48 stream-format chunk
size: 12 + 16 * entry_count
fields:
  - {at: 0x00, size: 4, type: u32le, name: block_count, level: proven, note: "238 for Worldwide FM; 512 KiB blocks"}
  - {at: 0x04, size: 4, type: u32le, name: block_size, level: proven, note: "0x00080000 = 524,288"}
  - {at: 0x08, size: 4, type: u32le, name: entry_count, level: proven, note: "1..8; 1 in the 28-byte Worldwide FM chunk"}
  - {at: 0x0C, size: "16 * entry_count", type: "entry[]", name: entries, level: proven}
```

```layout
title: 0x48 channel entry (16 bytes)
size: 0x10
fields:
  - {at: 0x00, size: 4, type: u32le, name: stream_id, level: proven, note: "0x1DE01D90 for the Worldwide FM channel"}
  - {at: 0x04, size: 4, type: u32le, name: sample_field, level: unknown, note: "694,244,880 at Worldwide FM (0x264D72000) - inconsistent with a 2-hour stream; do not use as a duration"}
  - {at: 0x08, size: 2, type: u16le, name: gain, level: unknown, note: "0xFF88 in the Worldwide FM entry"}
  - {at: 0x0A, size: 2, type: u16le, name: sample_rate, level: proven, note: "0xBB80 = 48,000"}
  - {at: 0x0C, size: 1, type: u8, name: codec, level: proven}
  - {at: 0x0D, size: 1, type: u8, name: channels, level: proven, note: "1 or 2 only"}
  - {at: 0x0E, size: 2, type: u16le, name: reserved_ff, value: 0xFFFF, level: observed}
```

### 3.3 `0xBD` marker / cue chunk

```layout
title: 0xBD marker record
size: 0x10
fields:
  - {at: 0x00, size: 4, type: u32le, name: name_hash, level: proven, note: "joaat of the lowercase cue name: trackid 0xA6D93246, Beat 0xE89AE78C, INTRO 0xDA8F5F53, OUTRO 0x5D40B28D; DJ/Medium/High/Low also resolve"}
  - {at: 0x04, size: 4, type: f32le, name: value, level: proven, note: "for trackid this is the song id as a float; int(round(value)) recovers it"}
  - {at: 0x08, size: 4, type: u32le, name: sample_offset, level: proven, note: "48 kHz frames; seconds = sample_offset / 48000; milliseconds = sample_offset / 48"}
  - {at: 0x0C, size: 4, type: u32le, name: unused, value: 0, level: observed}
```

The chunk may also contain region cues whose `value` is `joaat("Start")` =
`0x84DC271F` or `joaat("END")` = `0xB0C485D7`. Those are start/end pairs, not
song ids.

### 3.4 `0x55` data chunk and packet framing

`0x55` holds the codec payload. Two framings occur:

* **Raw.** PCM16 and PCM float32: the chunk is the sample stream, little-endian,
  interleaved by channel. `data_bytes / declared_samples` is exactly 2 or 4.
* **Blocked / sub-blocked.** Opus music and long-form speech: fixed 512 KiB
  blocks. Each block begins with a header area of `0x800` bytes (some banks
  `0x1000`); the packet grid starts immediately after it. The body is 2 KiB
  sub-blocks, each a sequence of `u16le length | packet` records followed by
  zero padding to the 2 KiB boundary. A zero length, or a record that would
  cross the boundary, ends that sub-block only.
* XMA2 uses 2,048-byte blocks (`BytesPerBlock = 2048` in the wrapper that
  decodes it).

For Worldwide FM: header `0x800`, 254 sub-blocks × 6 packets = 1,524 packets per
block, 20 ms per packet = 30.48 s per block; 361,588 packets total =
7,231.76 s = 2:00:31. **[proven]** against the container duration and an
independent FFmpeg decode.

The `0xA3` seek table advances by exactly 2,926,080 units per block
(2 × 30.48 s × 48 kHz), which independently confirms the block duration.

## 4. Decoded vs open

| Item | State | Confidence | Evidence |
|---|---|---|---|
| `ADAT` header and chunk table | decoded | proven | 7,159/7,159 parse, all chunk extents in range |
| `0x76` format chunk | decoded except `+0x0A`, `+0x0C`, `+0x1A` | observed | representatives across all four codecs |
| `0x48` format chunk | decoded except `+0x04` sample field | observed | 3,116 entries; 28-byte Worldwide FM chunk |
| `0xBD` marker chunk | decoded | proven | cue names resolve by joaat; 41/41 chapter times match the playlist |
| Opus payload | decoded | proven | libopus; mono bit-exact vs FFmpeg, stereo within 1 LSB on 24/435,840 frames |
| PCM16 / float32 | decoded | proven | exact byte/sample ratios; bit-exact vs FFmpeg |
| XMA2 payload | decoded by FFmpeg 9.1 | observed | no second independent XMA decoder on the machine |
| `0x36`, `0x5A`, `0x68`, `0xD9` chunks | located, unread | unknown | present in chunk tables |
| XMA2 rate outliers | located | unknown | six streams; low rate bits unresolved |
| EXE `CreateSourceVoice` formats | absent | awaiting EXE | title EXE not in dump |

**Smallest decisive next experiment.** For the six XMA2 rate outliers, read the
same AWC through the title's format reader once the EXE exists and compare the
`WAVEFORMATEX` it builds. Without the EXE, the next cheapest step is to sweep the
`0x76 +0x0C` word against decoded frame counts across all 1,818 XMA2 streams: if
it tracks encoder delay or block count, that closes one unknown field at zero
game-code cost.

## 5. Playback proof (Windows)

One real stream per shipped codec was decoded and submitted to a real XAudio2 2.9
source voice: PCM16 (`0x27DCD2000`), float32 (`0x697C43000`), XMA2
(`0x69DBC6000`), Opus mono (`0x129B000`), Opus stereo (`0x6903D1000`). For each:
frames submitted == decoded frames, `OnBufferEnd` == buffers submitted,
`SamplesPlayed` == frames, `starvation_events == 0`. **[proven]** on this host.

Windows **rejects** a native XMA2 source voice: eleven `XMA2WAVEFORMATEX`
variations all return `XAUDIO2_E_INVALID_CALL` (`0x88960001`). XMA2 must be
decoded to PCM first. **[proven]**

`Bink2Scarlett.dll` calls engine vtable `+0x38` after `XAudio2Create`, but on
XAudio2 2.9 that is `CreateMasteringVoice`, not `CreateSourceVoice` (`+0x28`).
A separate Bink path at RVA `0xB2CF` creates a **PCM16** source voice at `+0x28`.
The AWC formats are therefore not the ones Bink constructs. **[observed]**

## 7. Open questions

:::open[What do the `0x76` fields at +0x0A, +0x0C and +0x1A mean?]
`+0x0C` equals the declared sample count on the PCM16 and Opus-mono
representatives but not on float32 or XMA2. A whole-corpus regression against
decoded frame counts would settle whether it is an encoder delay, a loop point
or a format hash.
:::

:::open[What do the six XMA2 rate outliers encode?]
Rate words `32,007 / 32,016 / 32,035 / 32,040` coexist with `32,000` on streams
that all decode as 32 kHz XMA2. The low bits may be a fractional rate, a stream
index, or flags. Read the value from the EXE's format reader, or correlate it
with block count across all 1,818 XMA2 streams.
:::

:::open[How does the engine map the 1-8 entries of a `0x48` music chunk?]
3,116 entries are mono or stereo; chunks hold 1-8 of them. Only the selected
entry was decoded here. The EXE must confirm whether extra entries are alternate
mixes, languages or channel groups.
:::

:::open[Which AWC does each `Core.RadioStation.*` bank name belong to?]
The RPF9 name table is encrypted, so bank->AWC is proven for one station
(Worldwide FM, `0x264D72000`) and for five multi-track mixes by cue evidence.
The remaining 72 banks have no proven container edge.
:::

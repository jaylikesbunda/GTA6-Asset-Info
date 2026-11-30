# Bink 2 video

Purpose: the `KB2n` / `KB2j` movie container in `movies.rpf`, its header, frame
index, embedded Bink Audio 2 tracks, and the decode status of each layer.

Status: **live**. Container, frame index and audio are decoded; video decodes
only through a user-owned PC Bink 2 runtime, not through a codec implemented
here.

## 1. What it is for

Every movie in `movies.rpf` is Bink 2. The content is diegetic screen material -
TV, ads, arcade intros, particle-effect movies, set dressing and Snapmatic phone
videos - not story cutscenes. The engine opens a `.bk2` through the Bink
runtime, decodes video frames and one or more Bink Audio tracks, and presents
them on an in-world surface. The package's `Bink2Scarlett.dll` is the Xbox
runtime; it was not loaded or executed.

## 2. Corpus

`movies.rpf` is 8,832,481,776 B, SHA-256
`A0647C0325333DD42B25B00D85EE9B3915A55CE99127B97EF00662EF4866CBA4`, not sparse.

| quantity | value |
|---|---:|
| Bink files | **515** |
| signatures | 505 × `KB2n`, 10 × `KB2j` |
| declared media bytes | 8,831,336,892 |
| total duration | 14,181.333 s = 3 h 56 min 21 s |
| shortest / longest | 0.50 s / 533.83 s |
| frame rate | 30/1 for all 515 |
| files with audio | 196 (38.1 %) |
| audio tracks | 229 (165 × 1, 30 × 2, 1 × 4) |
| audio-bearing duration | 12,401.433 s = 3 h 26 min 41 s |
| silent files | 319 |
| truncated / weak matches | 0 / 0 |
| named files | 350 (324 exact 1:1 + 26 category-block) |
| group-only names | 165 |

`rpf9` reports 515/515 files found, 100 % media coverage, 0 zlib, 0 unexplained
bytes. The archive extent `0x0 .. 0x20E74F9F0` equals the file size; the last
18,928 B are an encrypted TOC/trailer (7.994 bits/byte). **[proven]**

Groups: `ArcadeGames` 24, `FFX` 73, `set_dressing` 13, `snapmatic` 67,
`TV` top-level 105, `TV/SPRT/BSKT` 233. The plaintext `core_binks` content list
has 536 paths; 22 listed names are absent and one TV file is unlisted, which is
why 165 files keep a group label only.

## 3. Byte layout

All integers little-endian.

```layout
title: Bink 2 container header (KB2n)
size: variable; frame index ends the header
fields:
  - {at: 0x00, size: 4, type: "char[4]", name: magic_revision, level: proven, note: "KB2 + revision byte 'n' (0x6E) or 'j' (0x6A); BIK + b/f/g/h/i/k also parsed"}
  - {at: 0x04, size: 4, type: u32le, name: file_size_minus_8, level: proven, note: "declared size = value + 8"}
  - {at: 0x08, size: 4, type: u32le, name: frame_count, level: proven}
  - {at: 0x0C, size: 4, type: u32le, name: largest_frame_size, level: proven, note: "upper bound for a frame allocation"}
  - {at: 0x10, size: 4, type: u32le, name: frame_count_copy, level: observed, note: "equal to frame_count or 0 in every file checked"}
  - {at: 0x14, size: 4, type: u32le, name: width, level: proven}
  - {at: 0x18, size: 4, type: u32le, name: height, level: proven}
  - {at: 0x1C, size: 4, type: u32le, name: fps_numerator, level: proven, note: "30 for all 515 files"}
  - {at: 0x20, size: 4, type: u32le, name: fps_denominator, level: proven, note: "1 for all 515 files"}
  - {at: 0x24, size: 4, type: "u8[4]", name: video_extradata, level: unknown, note: "four bytes; not interpreted"}
  - {at: 0x28, size: 4, type: u32le, name: audio_track_count, level: proven, note: "0..4 in this corpus"}
  - {at: 0x2C, size: 4, type: u32le, name: extra_field, level: unknown, note: "present only for revisions that carry it (BIK k; KB2 i/j/k/n). KB2n always has it; value not interpreted"}
  - {at: "0x30 (KB2n), else 0x2C", size: "4 * audio_track_count", type: "u32le[]", name: max_packet_sizes, level: observed, note: "per-track maximum decoded packet size; not otherwise used"}
  - {at: "after max_packet_sizes", size: "4 * audio_track_count", type: "{u16 rate, u16 flags}[]", name: audio_formats, level: proven, note: "rate 48000 in 229/229; flags 0x7000 (16-bit + stereo + DCT) ×227, 0x3000 ×2"}
  - {at: "after audio_formats", size: "4 * audio_track_count", type: "u32le[]", name: audio_track_ids, level: observed, note: "0/1/2/3, one per track"}
  - {at: "header", size: "4 * frame_count", type: "u32le[]", name: frame_index, level: proven, note: "absolute offsets; bit 0 is the keyframe flag, so offset = word & ~1"}
  - {at: "after frame_index", size: "declared_size - header_size", type: "frame[]", name: body, level: proven, note: "the last frame ends at the declared size"}
```

Header size = `index_offset + 4 * frame_count`; the first index entry must be
≥ header size and < declared size, and every entry must increase. All 515 files
satisfy this. **[proven]**

### 3.1 Frame

```layout
title: Bink 2 frame
size: variable
fields:
  - {at: 0x00, size: "repeated", type: "track_packet[]", name: audio, level: proven, note: "one per audio track, back to back: u32 size then u8 payload[size]; a zero size would mean no packet for that track in this frame (not observed in the samples)"}
  - {at: "after all track packets", size: "to the next index entry", type: "bytes", name: video_payload, level: unknown, note: "Bink 2 video bitstream; not decoded here"}
```

Each audio payload begins with a `u32` decoded-byte count that is **not** part
of the bitstream; the wrapper drops it. The frame's total length is
`index[i+1] - index[i]`, and the tooling validates that every declared track
packet fits inside that span.

### 3.2 Audio wrapper used to decode

FFmpeg 9.1's `binka` demuxer cannot read `KB2n` directly, so each track is
rewrapped without re-encoding:

```layout
title: UEBA ("ABEU") wrapper
size: 28 + 4 * packets + sum(packet sizes)
fields:
  - {at: 0x00, size: 4, type: "char[4]", name: magic, value: "ABEU", level: proven, note: "little-endian 'UEBA'"}
  - {at: 0x04, size: 1, type: u8, name: version, value: 1, level: proven}
  - {at: 0x05, size: 1, type: u8, name: channels, level: proven, note: "2 for every track"}
  - {at: 0x06, size: 2, type: u16le, name: reserved, value: 0, level: observed}
  - {at: 0x08, size: 4, type: u32le, name: sample_rate, level: proven, note: "48000"}
  - {at: 0x0C, size: 4, type: u32le, name: total_samples, level: proven, note: "sum of decoded-byte counts / (2 * channels)"}
  - {at: 0x10, size: 8, type: "u8[8]", name: reserved, value: 0, level: observed}
  - {at: 0x18, size: 2, type: u16le, name: chunk_entries, value: 0, level: observed}
  - {at: 0x1A, size: 2, type: u16le, name: terminator, value: 0, level: observed}
  - {at: 0x1C, size: "rest", type: "packet[]", name: packets, level: proven, note: "each = 2 reserved bytes, u16 packet_size, packet"}
```

FFmpeg's `binka` demuxer sets the audio version to Bink Audio 2 from this
wrapper; `binkaudio_dct` then decodes every packet with zero errors. This is
what identifies the codec as Bink Audio **2** DCT, not Bink Audio 1.

## 4. Decoded vs open

| Layer | State | Confidence | Evidence |
|---|---|---|---|
| RPF9 wrapper / extent | decoded | proven | declared count, trailer extent and file size agree |
| Bink container header | decoded | proven | 515/515 header + index validation |
| Frame index | decoded | proven | monotonic, first frame after header, last at declared size |
| Bink Audio 2 DCT | decoded | proven | 229/229 tracks decode, 0 errors |
| Audio packet framing | decoded | proven | packet==frame count; duration matches video within 0.033 s |
| Video bitstream (clean room) | **not decoded** | unknown | no FFmpeg Bink 2 decoder; forcing Bink 1 fails |
| Video through PC DLL | decoded | observed | user-owned `bink2w64.dll` 2021.05; 11/11 samples, 195 MP4s |
| Names | 350 / 515 | observed | 324 exact order + 26 category-block; TOC encrypted |
| Multi-track semantics | located | unknown | 30 × 2-track, 1 × 4-track; language vs stem not established |
| `video_extradata`, `extra_field`, `max_packet_sizes` | located | unknown | constant or unused in the corpus |

Video validation through the DLL: dimensions reported by the DLL match the
`.bk2` header for all 11 samples; mid-file frames decode with plausible luma and
non-black coverage; a 15 s MP4 (1280×720, 30 fps, H.264 High) compares to the
direct Bink frame at **PSNR 40.10 dB**. The NVENC batch verified four samples at
**37.39 / 40.97 / 41.34 / 40.42 dB** and all 195 MP4s pass `ffprobe`.
**[observed]**

Decode quirks that matter to any reimplementation: `BinkCopyToBuffer` needs an
explicit surface format (32-bit RGBx = flag 4; 24-bit flags 1/2 silently write
nothing in the 2021.05 x64 build); `BinkGoto(n)` decodes frame `n-1` on the next
`BinkDoFrame`, so random access needs `n+1`; positive pitch is top-down.

**Smallest decisive next experiment.** For a clean-room video path, take the
smallest `KB2n` file (`0x1f3cd4000`, 64 frames, 1280×720) and test whether its
first keyframe's block headers match the public Bink 1 intra-block grammar. If
they do not, a licensed RAD runtime is the only legal decoder; if they do, the
gap is entropy decoding rather than container structure.

## 6. Open questions

:::open[Is there a legal clean-room Bink 2 video decoder?]
No. FFmpeg 9.1 has only Bink 1; the Bink 2 bitstream is proprietary and no
public specification exists. The only working path in this project loads a
user-owned `bink2w64.dll` and must not be redistributed. A licensed RAD runtime
is the legal route.
:::

:::open[What are the 165 group-only file names?]
The RPF9 TOC is encrypted, and the `core_binks` list has 21 more names than the
archive has files. Exact assignment needs the TOC key or an independent
hash→name mapping. The cheapest probe is to test whether the 22 absent names
exist in another chunk or DLC.
:::

:::open[What do the 30 two-track and one four-track files carry?]
Tracks are not duplicates: the 2-track sample differs by ~4 dB RMS and
correlates 0.30; the 4-track correlation splits into pairs (0↔2 = 0.86,
1↔3 = 0.80). This is consistent with language or M&E stems, but only listening
or speech classification can decide.
:::

:::open[What are the `KB2n` extra header field and the per-track max packet sizes?]
Both are parsed and skipped. The extra field is required to reach the audio
tables; its meaning is unknown. A PDB or the Xbox runtime's reader would settle
it.
:::

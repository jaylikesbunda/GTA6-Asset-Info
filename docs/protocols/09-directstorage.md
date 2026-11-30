# DirectStorage and streaming

The title reaches DirectStorage through one import and then talks COM. The streaming path is a
hard boot dependency: a failure is an `int3`, not an error return.

## Factory and queue

| Item | Value | Confidence |
|---|---|---|
| Import | `XCRDAPI.dll!DStorageGetFactory` (IAT `0x06793FB8`, thunk `0x05F3FF80`) | proven |
| Call site | `sub_01D8E4D0`, exactly once, behind guard `sub_01D8E470` | proven |
| Factory singleton | `data_078F5E78`, aux table `0x062FC550` at `data_078F5E80` | proven |
| Staging hint | factory slot `+0x40` takes `0x02000000` (32 MiB) | inferred |
| Queue creation | `sub_028C9460`, factory slot `+0x50` | proven bytes |
| Failure | `int3` at `0x01D8E505` / `0x01D8E51C` | proven |

Queue descriptor (Xbox-X2 shape):

| Offset | Value | Reading |
|---:|---|---|
| `+0x00` | 0 / 1 | source type: file / memory |
| `+0x08` (u16) | `N + 0x3F` | capacity |
| `+0x0A` (u8) | 0 / 1 / 2 | priority low / normal / high |
| `+0x10` | `"fiDeviceDirectStorage"` pointer | constructor context/input, not the request count |
| `+0x18` | 1 | flag/stride, unresolved; the title always writes it |

The device's own count is at `+0x60`.

The public GDK 261000 struct is different: `DSTORAGE_QUEUE_DESC` has `SourceType` at `+0x00`,
`Capacity` at `+0x04`, `Priority` at `+0x08` and `Name` at `+0x10`; `DSTORAGE_QUEUE_DESC1` adds
`Options` at `+0x18`. The title writes capacity at `+0x08` and priority at `+0x0A`, so it is not
using the public struct. The offsets above are the title's observed shape.

## Requests

The title uses **0x48-byte Xbox-X2 objects**. The public GDK 261000 `DSTORAGE_REQUEST` is 0x40
bytes: `Options` at `+0x00`, `Destination` at `+0x08`, `DestinationSize` at `+0x10`, `Source` at
`+0x18`, `SourceSize` at `+0x28`, `IntermediateSize` at `+0x2C`, `CancellationTag` at `+0x30` and
`Name` at `+0x38`. Parsing the title's objects as the public layout misreads source, destination,
sizes and compression.

| Field | Meaning |
|---|---|
| option bit 0 | `ZlibDecompress` |
| option bits 1..4 | `BcpackMode` |
| option bits 5..20 | `SwizzleMode` in the public struct; preserve the whole option word |
| bit 21 (`0x200000`) | `DestinationIsPhysicalPages` - conditional |
| bit 22 (`0x400000`) | `SourceType`: memory source |
| bit 23 (`0x800000`) | `SourceIsPhysicalPages` |
| bits 26..29 | compressed-table path metadata in the X2 shape |

When the page-list helper returns null, the fallback writes the linear destination into `+0x08`
with bit 21 clear. Key destination kind off the bit per request, never off the caller path.

Two batching shapes exist: a packed-array walk that skips a prefix and enqueues a suffix, and a
compressed-table path that emits one request per chunk and chunks non-table fallbacks at ≤128 MiB.

## Completion

Completion is a status-array protocol, not a visible fence:

- `sub_000E88F0` enqueues status through queue slot `+0x20` and submits through `+0x30`;
- `sub_000E8960` polls the status array through `+0x18` with `Sleep(1)`.

The title polls index 0 without resetting it, so enqueue must make slot 0 non-complete
synchronously (or by submit at the latest). A stale success completes the batch before any request
runs. A failure must also clear pending, or streaming hangs forever.

No static chain from completion to page unpinning, detile, placement or residency is proven. Do not
assume one.

## Compression: what the title actually uses

| Format | Evidence | Status |
|---|---|---|
| Bink 2 video (`.bk2`, `.bik`) | `%s.bk2` / `%s.bik` strings, 23 `Bink2Scarlett.dll` imports | proven container; decode is in the DLL |
| BC-family textures | format mask `0x80010000100000`, dimensions rounded to 4 | proven alignment; DXGI mapping partial |
| zlib / BCPK / BCPack | **no plaintext codec string in the title** | request-path use unresolved |
| GDeflate | no evidence in the title | not established |

The `inflate`/`deflate` strings at `0x06781CE5` are ActionScript method names in the Scaleform
cluster, not a codec.

## Texture computer and detile

`sub_0193DE10` is the single placement switch:

| Path | Condition | Result |
|---|---|---|
| tiled | `byte[obj+0x44] & 0x10` | per-subresource tile table, then `CreatePlacedResourceX` (`+0x428`) |
| linear | otherwise | linear layout word, placed via `+0x428` |

Layout word at `+0x2C`: `0x100` linear, `0x102`, `0x10A`. `XGSuggestSwizzleMode` runs only for
format `0xFF` (unknown). Streamed mode `0x105` needs detiling.

`sub_016F7100` walks `mip_count` and array size and calls texture-computer slot `+0x40` per
subresource. `sub_05121980` is the cached variant: a 0x6C8-byte record keyed by a hash. Bink uses
the same computer for its plane slots.

## Consequences of the request shape

- `DStorageGetFactory` must succeed and slot `+0x40` must accept a 32 MiB staging size.
- The queue descriptor is the X2 shape, including `+0x18 == 1`.
- Requests are 0x48 bytes, with option bits preserved and bit 21 handled per request.
- A page list must be committed before work starts; early work writes into zero or stale pages.
- Completion must publish only after prior writes are visible.
- A page remap invalidates any cached detile result.
- Every Bink plane slot is registered before the first `BinkDoFrame`.

## Related

- [formats/04-textures](../formats/04-textures.md) - tile modes and formats
- [protocols/10-presentx](10-presentx.md) - submission and present


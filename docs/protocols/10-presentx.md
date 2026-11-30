# Presentation: `PresentX` and frame events

The frame is driven by one pump function. There is no static caller, so it is reached through a
runtime task or thread entry. The pump owns submission, the display-flip wait, `PresentX` and the
frame signal.

## The pump

`sub_02481E90` drains a lock-free ring of 0x60 records at stride 0x48, batches up to 256 command
lists, and performs these calls in order:

| RVA | Call |
|---|---|
| `0x024821B4` | `sub_02482660` - DMA/copy work via `+0x118` |
| `0x024821DD` | `ExecuteCommandListsX` (`+0x118`) |
| `0x02482405` | `WaitFrameEventX(event 2, timeout 0xFFFFFFFF, flags 0)` |
| `0x02482448` | alternate branch: `WaitFrameEventX(event 0, flags 2, &token)` |
| `0x024824C1` | `PresentX` (`+0x100`) |
| `0x02482608` | `Signal` (`+0x80`) |

An alternate present path at `sub_018C2270` uses the older queue shape `+0xF0`; `sub_01121170`
uses `+0x100` with `+0x280`, `+0x298`, `+0x290`.

## Pacing

`sub_0247AB10` sets pacing:

- `SetFrameIntervalX(output 0, intervalMicroseconds, period, 0)` at `0x0247ABD8`;
- `ScheduleFrameEventX` at `0x0247ABFC`.

The interval comes from a µs table at `0x061ECE60` (16667 / 33333 / 50000 / 8333 …). The period is
clamped to 2..3 (max 4) by dividing the target FPS into the refresh rate.

## Submission

Device bring-up `sub_02478440` creates:

- `D3D12XboxCreateDevice` (IAT `0x06793C18`);
- four queues (`+0x180`), 16-byte descriptors with dword0 = 2 and differing dword2 (1 / 2 / 3 / 0);
- **11** command lists (`cmp r13,0xb` at `0x02478CE0`), each reset with a null initial PSO;
- per-list setup `+0x420(0x100000,0,0)` and `+0x418(0xc380,0x20000,0)`.

Do not infer four compute queues from dword0 = 2; the descriptor meaning is unresolved.

The pump calls `+0x118` with `rdx = count`, `r8 = ppLists`, `r9 = global 0x075E0E88`, and a fourth
argument `3` on the stack. The proxy handler is three-argument `(count, lists, type)`, so the
position of the console submission type is unresolved for this site. After the call the pump
releases every list without waiting.

## Descriptor and root-signature conventions

| Item | Value |
|---|---|
| Descriptor stride | 32 B CBV/SRV/UAV, 16 B sampler |
| Default heap | `{Type=0, NumDescriptors=0xC38 (3,128), Flags=0, NodeMask=1}` |
| Root signature | translated from a packed console blob: 0x20-B params, 0x18-B ranges, 0x34-B samplers, version 2 |
| Global bindless signature | version 1.1, 0 params, 0 samplers, flags `0x80` |
| Xbox flags to mask | `0x01000000`, `0x02000000`, `0x80000000` |

## Pass → shader resolution

`sub_04F28BF0` resolves a 0x50-byte pass record (pass id + 19 shader hashes) into a **154 × 20**
index table; `0xFF` means the hash is absent. The loader chain is
`sub_01ADCC20 → sub_0247B530 → sub_0247B6C0 → sub_04F28BF0`, with a second path through
`sub_02499630`. A missing variant silently removes a geometry class.

## PSO cache

| Item | Value |
|---|---|
| Cache entry | 0x148-byte node; payload is the 0x108-byte serialized descriptor at `+0x40` |
| Cache file | `.d3d12PipelineCache`, 0x80-byte header, magic `0x00095350`, two 32-byte ids, u64 id |
| Graphics deserialize | background job `sub_024774C0` calls `+0x1C8`; failures are skipped |
| Compute path | `sub_0247FD30` cache → `+0x218` → `+0x1F0(pDesc, 0, NULL, &IID, &out)` |

The cache key is the raw shipped shader bytes, so any substitution changes the key.

## What the title assumes

| Assumption | Consequence if violated |
|---|---|
| `PresentX` is gated by `WaitFrameEventX(event 2)` | pump stalls; no picture |
| Both queue shapes exist (`+0xF0` and `+0x100`) | device loss or frozen output |
| `+0x118` accepts up to 256 lists and a fourth stack argument | dropped frames or `DXGI_ERROR_INVALID_CALL` |
| Descriptor strides are 32 B CBV/SRV/UAV and 16 B sampler | textures bind to the wrong descriptor |
| Root signatures are translated, not authored | root-signature creation failure |
| Descriptor heaps hold 3,128 entries | missing draws if capped below the console size |

## Related

- [protocols/03-d3d12x](03-d3d12x.md) - device extensions and console PSO blobs
- [exe/map](../exe/map.md) - frame loop and pass resolver


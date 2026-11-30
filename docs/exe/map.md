# One frame at a glance

The short architectural map. The detailed evidence stays in the local research notes.

```mermaid
flowchart LR
  subgraph CPU["CPU: simulation and recording"]
    IN[Input / GameInput / network] --> SIM[Simulation and animation]
    SIM --> PHYS[Physics / buoyancy / cloth]
    PHYS --> WATER[Water: DeepOcean sim + passes]
    WATER --> VIS[Visibility / meshlet culling]
    VIS --> GBUF[G-buffer recording]
    GBUF --> LIGHT[Deferred/tiled lighting + shadows]
    LIGHT --> POST[Post / reflections / UI]
  end
  subgraph GPU["GPU submission"]
    REC[Render thread sub_023CEFE0<br/>11 command lists]
    Q["Queues<br/>ExecuteCommandListsX +0x118"]
    PRES[Present pump sub_02481E90<br/>PresentX +0x100]
  end
  POST --> REC
  REC --> Q
  Q --> PRES
  STREAM[Streaming: DStorage, XG detile, Bink] -.-> GBUF
  AUDIO[xapu / AcpHal / XDsp] -.-> PRES
```

## Frame and present

`sub_02481E90` drains a lock-free ring of 0x60 records at stride 0x48, batches up to 256 command
lists, and has no static caller, so it is reached through a runtime task entry.

| RVA | Action |
|---|---|
| `0x024821B4` | `sub_02482660`, DMA/copy work via `+0x118` |
| `0x024821DD` | `ExecuteCommandListsX` (`+0x118`) |
| `0x02482405` | `WaitFrameEventX(event 2, timeout 0xFFFFFFFF, flags 0)` |
| `0x02482448` | alternate: `WaitFrameEventX(event 0, flags 2, &token)` |
| `0x024824C1` | `PresentX` (`+0x100`) |
| `0x02482608` | `Signal` (`+0x80`) |

Pacing: `SetFrameIntervalX` (`+0x270`) and `ScheduleFrameEventX` (`+0x278`) in `sub_0247AB10`;
statistics in `sub_024826A0` (`+0x288`). Alternate present paths: `sub_018C2270` (`+0xF0`),
`sub_01121170` (`+0x100`).

## Device bring-up

`sub_02478440` calls `D3D12XboxCreateDevice`, `XMemVirtualAlloc`, the `XboxBvhBuilder` constructor,
four queues (`+0x180`) and 11 command lists. Each list gets `+0x420(0x100000,0,0)` and
`+0x418(0xc380,0x20000,0)` before first use.

All four 16-byte `+0x180` descriptors carry dword0 = 2, which contradicts a simple "dword 0 = type"
reading; dword2 differs (1, `0x04030201`, 3, 0). The descriptor meaning is unresolved.

## Pass resolution

`sub_04F28BF0` is the pass-to-shader resolver. For each 0x50-byte record (pass id plus 19 hashes) it
scans the shader array `[obj+0xC80]` with count `[obj+0xCF8]` and writes a 154 x 20 byte index table
at `+0x08`; `0xFF` means absent.

Loader chain: `sub_01ADCC20 -> sub_0247B530 -> sub_0247B6C0 -> sub_04F28BF0`, with a second path via
`sub_02499630`.

## Frame/resource scheduler

A scheduler candidate exists separately from the pass resolver. Anchors: TLS graph accessor
`sub_012EC210`, node constructor `sub_0258D750`, dependency builders `sub_00143120` and
`sub_00143BB0`, ready-node selector `sub_04E53EF0`, worker emitter `sub_04DA4110`, execution wrapper
`sub_00063CD0`.

Nodes carry a workload pointer at `+0x50`, a scheduler thunk at `+0x68`, owner/index/state fields,
dependency counters, class byte `+0xE3` and class mask `+0xE4`; construction is capped at 0x401
nodes. The bridge to the render loop and present pump is unresolved in both directions.

## Resources and mesh

| Item | Fact |
|---|---|
| Descriptor heaps | 3 device sites; two use `{Type=0, NumDescriptors=0xC38 (3,128), Flags=0, NodeMask=1}` |
| Command signatures | 5 device sites in `sub_02478440`, all `IID_ID3D12CommandSignature` |
| Placement | 74 `+0x428` sites in 53 functions, descriptor-shaped |
| Mesh/indirect | `+0x408` sites are one-index meshlet loops or pointer calls; top `+0x1E8` sites are hash/sampler calls |
| List `+0x1F0` | `CopyMemoryToMemoryX`; device `+0x1F0` is `CreateComputePipelineStateX` |

## Shader, PSO and audio anchors

| Area | Fact |
|---|---|
| PSO cache entry | 0x148-byte node; 0x108-byte serialized descriptor at `+0x40` |
| Cache file | `.d3d12PipelineCache`, 0x80-byte header, magic `0x00095350` |
| Graphics deserialize | background job `sub_024774C0` calls `+0x1C8`; failures are skipped |
| Compute path | `sub_0247FD30` cache -> `+0x218` -> `+0x1F0` |
| Root signature | 0x20-byte params, 0x18-byte ranges, 0x34-byte samplers, version 2, bindless flags `0x80` |
| Shader bytes | `DXBC` plus `PRIV` chunk, optional `0xdce7` compressed blob |
| Audio heap | 350 shape contexts, `ApuAlloc(0x222e00)`; per-voice 0x1700+0x200 |
| Audio buffer | type-3 record 0x280/slot, data at `base+0x14000+slot*0x1e00` |

## Open questions

- What do the four queue descriptors mean?
- What connects the scheduler nodes to the render loop and present pump?
- Which receiver owns each colliding vtable offset?
- What is the pass-to-shader resolver's consumer?

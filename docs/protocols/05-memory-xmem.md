# Memory (`XMem`)

On Xbox, CPU and GPU share physical memory. `XMem` returns a pointer that is both CPU-readable and
GPU-visible, and the title can assert that property. On Windows a D3D12 resource is not a CPU
pointer, which is the central difference.

## API

```c
PVOID XMemAlloc(SIZE_T size, ULONGLONG attributes);
VOID  XMemFree(PVOID address, ULONGLONG attributes);
BOOL  XMemVirtualQuery(HANDLE process, PVOID address,
                       PXMEM_BASIC_INFORMATION buffer);
BOOL  XMemGetWorkingSetStatistics(DWORD flags,
                                  PXMEM_WORKING_SET_STATISTICS stats);
```

The 64-bit attribute word and `BOOL` returns are the public-doc shape. The full attribute and
statistics layouts are not public.

## Attribute words

Two shipped words are decoded field by field:

| Word | Object | Page size | Allocator | Alignment | Memory type |
|---|---:|---:|---:|---:|---|
| `0xA8004000` | 0 | `XALLOC_PAGESIZE_64KB` | 0 (game) | `XALLOC_ALIGNMENT_256` | `XALLOC_MEMTYPE_GRAPHICS_COMMAND_BUFFER_WRITECOMBINE` |
| `0x05E50000` | 0 | `XALLOC_PAGESIZE_4KB` | 229 (middleware) | `XALLOC_ALIGNMENT_32` | `XALLOC_MEMTYPE_HEAP_CACHEABLE` |

The GDK union is `ObjectType:14`, `PageSize:2`, `AllocatorId:8`, `Alignment:5`, `MemoryType:4`,
`Address32BitMapping:1`, `reserved:30`. Allocator ids 192 to 255 are reserved for middleware.

## Query contract

The shipped BVH validator passes `GetCurrentProcess()`, a candidate pointer and a 64-byte zeroed
buffer. It reads:

| Offset | Field | Requirement |
|---:|---|---|
| `+0x20` | `State` | `MEM_COMMIT` (`0x1000`) |
| `+0x24` | `Protect` | `PAGE_READONLY` or `PAGE_READWRITE` for the source acceleration structure |
| `+0x30` | `XMemFlags` | the allocation must be GPU-visible |

The source acceleration structure requires all three; destination structures, index and vertex
buffers require `State` and GPU access.

## Working set

FSR4 calls `XMemGetWorkingSetStatistics(0x20000001, &stats)` at seven sites and reads the qword at
`+0x08`. On a PC, VRAM is not part of the process working set, so a GPU-backed byte count has to be
tracked separately.

## Low-4-GiB GPU addresses

The console can place descriptor tables below 4 GiB. Windows cannot be asked for a range: a resource
gets whatever VA the driver assigns. Observed: RTX 3060 placed at `0x08250000`; WARP at
`0x100000000`, which is outside the range. This is a real console/PC difference, not a tuning
issue.

## What has no public equivalent

| Console behaviour | PC |
|---|---|
| Physical/virtual title partitions | Ordinary committed memory |
| Unified CPU/GPU coherency | Explicit flush/refresh or driver-managed custom heaps |
| 64 KiB / 2 MiB / 16 MiB pages | 4 KiB commit, larger pages best-effort |
| Memory budget enforcement | Diagnostic counters only |
| Residency and eviction (`XMemEvict`) | D3D12/DXGI residency |
| Tags (`XMemMakeTag`) | No equivalent |
| Physical-page mapping | Not public |
| Full query/statistics layouts | Not public |

## Open questions

- What attribute words does the title use? Only two middleware words are observed.
- Is the 64-byte query buffer always the validator's? Four observed sites agree.
- Does the title depend on sub-4-GiB descriptor tables? The shader evidence says the console does.

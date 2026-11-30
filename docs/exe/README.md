# Executable

A static map of `game_scarlett_master.exe` (Xbox Series 1.0.2.1). Nothing here loads or executes the
target.

| Fact | Value |
|---|---|
| SHA-256 | `e95020b2fa4a721db3df59fdecf75621730ac559d8835252f6c3b658d5a08993` |
| Image base | `0x140000000` |
| Entry | `0x056A1EC8` (CRT stub) |
| `.text` | 0x005F3F966 bytes |
| `.pdata` | 299,257 functions |
| Build stamps | `GRDK, April 2025 GRDK Update 2` (10.0.26100.4061) and `GRDK, October 2025` (10.0.26100.6151) |
| Compiler | `clang.19.1.7_rsg-llvm` (RSG-LLVM 0.0.55) |
| PDB | not present |

## Method

The PE is indexed once into SQLite. Queries cover strings, imports, xrefs, disassembly, call graphs
and candidate COM vtable offsets. Evidence is `.pdata` boundaries, validated `rel32` call edges,
import-thunk resolution, RIP-relative xrefs and call-site argument windows.

Labels used throughout:

- **proven**: a direct import, vcall, string xref or instruction bytes.
- **inferred**: control-flow or data-shape reasoning.
- **unresolved**: not established.

A vcall offset is a candidate, not an interface. The same byte offset means different methods on
different receivers, so every offset is paired with the call site that identifies it.

## Structure

```text
simulation -> physics -> water -> visibility -> G-buffer -> lighting -> post/UI
                                                        |
                                              render recording (11 lists)
                                                        |
                                              queues (ExecuteCommandListsX)
                                                        |
                                              present pump (PresentX)
```

| Area | Page |
|---|---|
| Frame loop, present pump, pass resolver, resources | [map.md](map.md) |

## Subsystems mapped

Rendering pipeline and frame graph; pass registry and shader-index resolver; render/resource
scheduler; shader and PSO creation; descriptor heaps; memory and aliasing; streaming and
DirectStorage; texture streaming; water and physics; skinning and animation; audio; GPU readbacks;
ray tracing; threads; gameplay scripting; input and UI; network services; settings keys; interface
collisions.

## Limits

- The binary is string-poor; many `.text` printable runs are instruction bytes.
- There are no MSVC RTTI class names for engine types and no CompleteObjectLocators.
- Only 983 of 17,302 code-pointer runs are vtable-like; most are jump tables.
- Static evidence proves a call site and a receiver offset, not the interface.
- Trailing code and data in a shader span are outside the decode claim.

## Related

- [map.md](map.md) - the short architectural map
- [formats](../formats/README.md) - asset formats the executable consumes
- [protocols](../protocols/README.md) - platform interfaces it calls

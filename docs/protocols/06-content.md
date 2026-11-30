# Content and archive mounting

How the title finds content, and why a loose build layout is not the same as a retail package.

## Retail package vs build layout

| Aspect | Retail | Loose build layout |
|---|---|---|
| Container | XVC/XVD, signed, encrypted regions | Plain directory |
| Integrity | Signature, hash tree, block map | No container signature; files may be individually signed |
| Mount | HostOS mounts the XVD; the title mounts its package | A directory is mapped directly |
| Names | Package catalog plus RPF9 TOC | RPF9 TOC encrypted; names from body, database or GXT |
| Write path | Title-local storage under the package/user data | A normal directory |

A loose layout must not be treated as a retail package. There is no catalog synthesis and no
identity emulation in this documentation.

## What content access needs

1. A root directory.
2. Path normalisation, with traversal rejected and a documented case policy.
3. Archive access by offset and extent, without requiring the TOC.
4. Name resolution: the title's own index where it exists, otherwise body-derived names,
   `gta6.db`, GXT keys or explicit joins.
5. An override order when the same logical asset exists in several packs. The retail rule is not
   proven.
6. Streaming policy: which cells and LODs load, and when. That is engine logic, not a file API.
7. Read-only treatment of content.

## Layout

```text
package/
  data/ttdb/<family>/*.ttpf        RDS5 tables (terrain, maps, peds, props, ...)
  pack/<pack>/*.rpf                pack archives (story, BVH4, rest-of-world)
  *.rpf                            top-level archives
  MicrosoftGame.Config             package identity and VM policy
  appxmanifest.xml                 package manifest
  gameos.xvd                       encrypted system image, not content
  Catalog000.bin                   opaque catalog, not content
```

The startup path reads `data/ttdb/ui/platform.ttpf` (222,976 bytes, `RDS5`, 3 entries, first payload
`ETPF@0x100`).

## RPF9 access without the TOC

- Read the 0x60-byte header: magic `9FPR`, three offsets, id, file count.
- Carve payloads by signature (`ADAT`, `RSC8`, `PSIN`, `KB2n`, `RDS5`, ...).
- Use body-derived names where a resource carries one, and label them provisional.
- Join hashes through `gta6.db` and explicit typed/GXT keys. Never substring match.
- Treat a valid header as proof of the header only, not of internal completeness.

See [formats/01-rpf9](../formats/01-rpf9.md) and
[formats/02-archive-names](../formats/02-archive-names.md).

## Override and streaming unknowns

The retail title likely has a pack-override order and a streaming cell model. Neither is proven:

- `pack/story000`, `pack/core_restofworld` and `pack/shared_minigame000` overlap in content
  families.
- The layout manifest lists chunks but not runtime priority.
- The TOC is encrypted, so duplicate logical paths cannot be enumerated cheaply.

## Open questions

- What content root does the title expect?
- What is the pack override order?
- Is the RPF9 key static engine logic or package-bound? Only the executable's key-load path could
  answer, and that path is outside this documentation.

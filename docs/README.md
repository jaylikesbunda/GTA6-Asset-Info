# Documentation

Technical notes on how the Xbox Series build of GTA VI is packaged, how its executable is
structured, and how its asset formats work. This is a starting point for modders and researchers.

Everything is confidence-labelled. `proven` means reproduced over many samples or checked against
an independent decoder; `observed` means consistent with the corpus; `inferred` means a plausible
reading that has not been settled; `unknown` means exactly that.

## Start here

| If you want to... | Read |
|---|---|
| See where assets live | [modding/README](modding/README.md) |
| Understand the archive container | [formats/01-rpf9](formats/01-rpf9.md) |
| Understand textures | [formats/04-textures](formats/04-textures.md) |
| Understand models | [formats/07-models](formats/07-models.md) |
| Understand the executable | [exe/README](exe/README.md), then [exe/map](exe/map.md) |
| Understand the platform interfaces | [protocols](protocols/README.md) |
| Know what is proven | [overview](overview.md) and [content](content.md) |

## Sections

| Section | Contents |
|---|---|
| [Overview](overview.md) | Scope, evidence levels, what is and is not proven |
| [Content](content.md) | What the package contains, by area |
| [Legal](legal.md) | What this documentation does and does not cover |
| [Formats](formats/README.md) | 29 pages: RPF9, RSC8, textures, models, map, audio, video, animation, scripts, materials, world, timecycle |
| [Protocols](protocols/README.md) | 8 pages: GDK, D3D12.X, XMem, content mount, DirectStorage, PresentX, package |
| [Modding](modding/README.md) | Where assets live, character appearance, and the container chain |
| [EXE](exe/README.md) | Static structure: frame loop, present pump, pass resolver |

## Conventions

- Offsets are hexadecimal and archive-relative unless stated. Values are little-endian.
- Hashes are hex. Where a name is known it is the case-sensitive joaat of that name.
- Coordinates are RAGE Z-up, right-handed, metres. glTF is Y-up:
  `gltf(x, y, z) = rage(x, z, -y)`.

## Verification

Protocol and executable pages were checked against the Microsoft GDK 261000 headers and a static
index of the retail executable. Asset-format pages come from package evidence and carry confidence
labels; they were not re-derived from the GDK or the executable.


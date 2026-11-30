# Formats

Byte-level specifications for the Xbox Series 1.0.2.1 build. Every field carries a confidence
level and every page ends with its open questions.

## Confidence

| Label | Meaning |
|---|---|
| **proven** | Holds over many samples, or agrees with an independent decoder |
| **observed** | Consistent with the corpus; not independently checked |
| **inferred** | Plausible reading, not settled |
| **unknown** | Exactly that |

A "proven" field is proven for the corpus examined, not for every build. Other title versions may
differ.

## Conventions

- Offsets are hexadecimal, little-endian unless stated.
- Hashes are hex. Where a field or enum name is known, it is the case-sensitive joaat of that name.
- RAGE is Z-up, right-handed, metres. glTF is Y-up: `gltf(x, y, z) = rage(x, z, −y)`.
- A payload that inflates correctly is **decoded**. A name guessed from a nearby string is
  **inferred**.

## Pages

| Page | Subject | State |
|---|---|---|
| [01-rpf9](01-rpf9.md) | `9FPR` archive container, header, extents, encrypted TOC | Header proven; TOC blocked |
| [02-archive-names](02-archive-names.md) | Recovering names without the TOC | Partial |
| [03-resources](03-resources.md) | RSC8 resource envelope, page streams, pointer bases | Decoded |
| [04-textures](04-textures.md) | Texture records, formats, tile modes, BCPack | 92% readable; BCPack open |
| [05-ttpf](05-ttpf.md) | `RDS5` / `.ttpf` tables | Decoded |
| [06-shaders](06-shaders.md) | XDAT/NOBC containers, PSV0, FSSM | Container decoded; translation partial |
| [07-models](07-models.md) | Drawables, vertex streams, meshlets, LODs, skinning | Geometry proven for 782/782 |
| [08-collision](08-collision.md) | `phBound` bodies, BVH, triangles | Vertices proven; surface names open |
| [09-map-data](09-map-data.md) | Placements, meta resources, batches, interiors | Decoded; joins partial |
| [10-audio](10-audio.md) | `ADAT`/AWC, codecs, stream layout | Decoded |
| [11-video](11-video.md) | Bink 2 movies | Container decoded; codec external |
| [12-animation](12-animation.md) | Animation containers and tracks | Clip metadata decoded; skeleton open |
| [13-scripts](13-scripts.md) | PSIN script documents, LSNS tables | Document model decoded; no bytecode |
| [14-pso-rbf](14-pso-rbf.md) | Typed PSO and RBF documents | Decoded |
| [15-localization](15-localization.md) | GXT keys and locale variants | Decoded |
| [16-hashes](16-hashes.md) | The joaat hash and its seed | Proven |
| [17-database](17-database.md) | `gta6.db` metadata database | Partial |
| [18-music](18-music.md) | `music.dat` records | Decoded |
| [19-community-notes](19-community-notes.md) | GTA6-Asset-Info results checked locally | Sourced |
| [20-interiors](20-interiors.md) | MLO interiors, rooms, portals, entity sets | Decoded |
| [21-vehicle-paint](21-vehicle-paint.md) | Vehicle paint layers and vehicle tables | Partial |
| [22-materials](22-materials.md) | Material classes, parameter names, texture slots | 77/229 parameters |
| [23-collision-surfaces](23-collision-surfaces.md) | Bounds layout and surface categories | Geometry proven; names open |
| [24-navmesh](24-navmesh.md) | 128 m navmesh tiles, polygons, flags | Decoded; most flags open |
| [25-lights](25-lights.md) | Archetype light extensions and light attributes | Decoded |
| [26-roads](26-roads.md) | Road graph nodes, links, lanes, speed limits | Decoded; 34/51 flags |
| [27-other](27-other.md) | PSO, RBF, BVH4, audio, animation, body shape, video, UI | Mixed |
| [28-radio](28-radio.md) | Radio station resolution and scheduling | Inferred |
| [29-timecycle](29-timecycle.md) | Timecycle modifier XML and verified post-processing tags | Verified subset |

Pages 20-28 are adapted from [GTA6-Asset-Info](https://github.com/jaylikesbunda/GTA6-Asset-Info)
(GPL-3.0) and checked against local evidence. They use the same confidence labels.

## Where the names come from

The RPF9 TOC is opaque, so there is no archive-level path list. Names come from:

1. `name.#xx` strings inside system pages;
2. `gta6.db` archetype and label tables;
3. GXT localization keys;
4. explicit hash joins against a candidate list.

Never substring-match a hash. Record which source produced a name and treat it as provisional.

## The biggest open problems

- **RPF9 TOC**: encrypted or keyed-hash; no public-field, compression or AES sweep has produced a
  structured table.
- **BCPack BC3-BC7**: the Xbox hardware codec; BC1 is experimental.
- **Collision surface names**: the surface id hash is unknown.
- **Drawable → placement join**: the placement archive has an encrypted TOC, so the map join is
  partial.
- **Vehicle details**: wheel scale, secondary colours and liveries are not fully decoded.

## Related

- [modding/](../modding/README.md) - task-oriented use of these specs
- [protocols/](../protocols/README.md) - platform contracts
